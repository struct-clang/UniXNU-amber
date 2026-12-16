# UniXNU Amber

Early research and porting workspace for the Yandex Phone (Amber). The
repository was forked from the Clover port as a source of reference material;
its Clover board files and drivers are kept under [`references/clover/`](references/clover/).
They are not an Amber configuration and have not been validated on Amber.

## Current status

| Area | Status | Evidence |
| --- | --- | --- |
| Device identification | Documented | [`notes/amber-device.md`](notes/amber-device.md) |
| SoC support fit | Provisional local SDM630 probe; pinned shared layer still needed | [`notes/porting-feasibility.md`](notes/porting-feasibility.md) |
| Android boot image | Active slot verified against matching OTA; appended-DTB boot mechanism identified | The active 64 MiB `boot_b` partition is the matching 2020-07-24 OTA boot image followed by zero padding. The live FDT differs from its stored Amber FDT only in splash size. A stock boot image uses an `Image.gz-dtb` container: one 11.5 MB gzip member followed by 111 concatenated FDTs, including the live `qcom,sdm630-mtp` model, so the bootloader selects and fixes up an appended DTB rather than reading a `dtbo` partition. The header's kernel/ramdisk/tags addresses fit inside the configured `Kernel` region, but the loader does not use them: public `BootLinux.c` and the binary's debug strings show it computes the kernel address from the RAM-partition base plus a PCD offset and places the ramdisk/DTB downward from the end of the reserved kernel buffer; the exact PCD values and runtime table are not captured. |
| Memory reservations | Configured pre-handoff map sourced; ABL splash fixup identified; runtime HOB uncaptured | Android reports the `0x000ff000` splash-to-DFPS gap as System RAM after handoff. The active XBL embeds `uefiplat.cfg`, whose 14-row `[MemoryMap]` gives each DDR region a post-handoff type (`Conv` for the 148 MiB DXE heap; `BsData` for `FV Region`, `UEFI FD` at `0x9fc00000`, `SEC Heap`, `CPU Vectors`, `MMU PageTables`, and `UEFI Stack`; `Reserv` for `Kernel`, `SMEM`, and `ABOOT FV`; `LdData` for the 36 MiB display span; `RtData` for `DBI Dump`, `Log Buffer`, and `Info Blk`) and an MMIO map including GICD `0x17a00000`, GICR `0x17b00000`, and QTIMER `0x17900000`. Active `abl_b` disassembly matches Qualcomm's `UpdateSplashMemInfo`: it reads `DisplaySplashBufferInfo` and rewrites the splash `reg`; whether it succeeded on the captured boot and its runtime size remain unknown. The debug UEFI `LinuxLoader` calls `GetMemoryMap`/`ExitBootServices`, asserts on a HOB list, and uses `EFI_RAMPARTITION_PROTOCOL`. DarwinBoot source can query the PI HOB list through `gEfiHobListGuid`; the combined map/HOB probe compiles in an isolated UniXNU copy against Mu_Basecore `release/202608`. The live ADSP node overlaps the first 8 MiB of the DXE heap, so later stages re-carve the configured map. Rooted Android exposes SMEM debugfs, but `smem/mem` reports `SMEM_HEAP_INFO is NULL`; `logfs` is empty, `logdump` is zero-filled, and `smem_log` holds modem traffic, none of which provides the runtime descriptor list. A supported non-persistent launch path and on-device capture remain outstanding. |
| Minimal ADT inputs | Host prototype compiled | [`drafts/amber-platform-minimal.dts`](drafts/amber-platform-minimal.dts) compiles and generates an ADT with eight CPUs, PSCI SMC, and the live GIC registers; it is not a full board tree. |
| Amber XNU kernel work | Experimental SDM630 target now builds and prelinks through the regular UniXNU driver; not boot-tested | The patched `build-xnu-4k-baseline.sh` Make path produced a 19,186,544-byte arm64 Mach-O executable (SHA-256 `1a4ea65b…a250dd`) with iOS 17.0 metadata, `__start`, both driver classes, and the actual sleep-hook definition. The regular `unixnu build kernel` path then selected `machine_config = "SDM630"`, applied 63 XNU patches, built the archive set, and linked a 19,091,704-byte kernel (SHA-256 `9a92ee91…0eaa7c`); its profile prelink produced a 51,937,280-byte candidate (SHA-256 `7b96d0e0…9eea5a`) with the same 30 components, 69,294 bindings, and 7 interfaces as the direct run. Both prelink tool reports are deliberately unqualified and the 30 components remain iPad board drivers. The probe device and SoC feed are now committed under `pipeline/`; a build from those inputs with the two-cluster draft applied 64 patches and linked a 19,074,544-byte kernel (SHA-256 `41e7699d…`) and a 51,916,800-byte prelink (SHA-256 `3e70e452…`). The target uses eight CPUs and an Affinity1 reset-vector path; live Android maps them to two four-core Affinity1 groups. The two-cluster draft also sizes the exception-entry `cluster_offsets` table for AFF1 0/1, avoiding an out-of-bounds read on the second cluster. The optional Cortex-A53 SMPEN write remains disabled because EL3 access permissions at handoff are unknown. No image has been booted; the pinned SDM630 SoC layer, Amber board/profile, boot payload, and device verification remain incomplete. Full command and hash details are in [`notes/porting-feasibility.md`](notes/porting-feasibility.md). |
| Early GIC and timer setup | SDM630 GICv3 path and ArmCpu/ArmDTPlatform code are in a Make-built kernel | Amber exports `/arm-io/intc` and uses timer INTID 19. The `ArmCpu` archive enables INTID 19, and the Make-built kernel contains ArmCpu and ArmDTPlatform symbols plus the sleep-hook variable. Runtime platform configuration, legacy timer initialization, Group 0/Group 1 ownership, and timer interrupt delivery remain unverified. |
| Bootloader readout | Documented | Fastboot reports `kernel: uefi`, `unlocked: yes`, `secure: yes`, and A/B slots with B active. |
| iOS boot on Amber | Not tested | No Amber iOS image has been built or booted; no bootloader settings or partitions have been changed. |
| iOS user interface on Amber | Not tested | No iOS image has been built or booted on this phone. |
| Reference ports | Available for study | [`references/clover/README.md`](references/clover/README.md) and [`notes/porting-feasibility.md`](notes/porting-feasibility.md) |

## Device

The connected handset identifies as YNDX-000SB, codename Amber. Android reports
the `sdm660` software platform name, while the LineageOS device tree identifies
the handset's SoC as Snapdragon 630 (`sm630`). See the device and feasibility
notes for sources, observations, and open hardware questions. No phone serial
number or account data is recorded here.

## Next work

1. Turn the now host-verified machine selection into a standalone pinned SDM630
   SoC layer. The probe feed is version-controlled under `pipeline/soc` and the
   regular driver selects `machine_config = "SDM630"` and builds/prelinks
   through the machine-selection and object-path drafts, including the ArmCpu
   archive's machine-specific compile-record lookup. The disposable Make build
   contains the INTID 19 adapter and corrected early Group 0 mask, but no
   interrupt has been observed. A two-cluster draft now models the live FDT's
   two four-core AFF1 groups and two L2 nodes without enabling `HAS_CLUSTER`,
   but the scheduler and processor-set behavior is unverified. Next, publish
   the feed as its own pinned repository, validate the two-cluster topology on
   the phone, establish SMPEN access before enabling caches, integrate a
   complete board/profile path, and keep sleep disabled until its wake path is
   implemented.
2. Resolve DarwinBoot's XNU memory window before an Amber boot attempt. Its
   256 MiB minimum needs one contiguous conventional-memory run with the pinned
   iOS 17 profile; the explicitly configured DXE heap is 148 MiB, and the
   runtime map is unknown. The alternative excluded-range path needs a real
   backport to XNU 10063.141.1: the source-aligned draft at
   [`drafts/amber-xnu10063-window-memory.patch`](drafts/amber-xnu10063-window-memory.patch)
   compiles its five changed C files with the recorded probe commands, but it
   is not in the profile or linked into a kernel. Capture a qualifying runtime
   map or complete and qualify that backport.
3. Replace the donor prelink components with an Amber-viable driver path. The
   pinned iPadOS 17.7.11 kernelcache matches its profile hash and the profile
   prelink parameters now assemble through `unixnu build`, but its 30 components
   are iPad board drivers and the tool output is deliberately unqualified.
   Define which platform components can be replaced by an SDM630/Amber layer
   instead of relying on the donor bundle.
4. Build Amber's UEFI launch path before capturing its runtime map. The
   combined map/HOB probe compiles in an isolated workspace, but the tracked
   board is host-only and has no firmware or boot-image configuration. The
   public SDM660 EDK2 tree matches selected CPU, GIC, timer, vector, and stack
   constants, but its 32 MiB FD placement and DXE memory map differ from
   Amber's 3 MiB FD and 148 MiB configured heap. Use it as a code scaffold and
   implement Amber-specific DSC/FDF and memory-map libraries; then pack and
   inspect a one-shot candidate. Capture ABL's `UpdateSplashMemInfo` input and
   output, then the runtime memory map/HOB, to confirm whether its framebuffer
   size creates the live 35 MiB node and whether the `0x000ff000` tail is
   reserved before handoff. Android currently establishes the gap only as
   System RAM after handoff.
5. Locate a verifiable source archive or build manifest for the matching
   2020-07-24 Android package to pin the exact kernel source commit; the
   closest identified public board-specific snapshot is `a054ec2` (4.4.205),
   while the installed kernel is 4.4.206.
6. Locate a matching UniXNU SDM630 shared layer or define what a new one needs;
   keep SDM660 reuse limited to individually checked interfaces.
7. Add an Amber board description and bring-up notes with citations for every
   hardware-specific value, then validate each stage with logs from the actual
   handset before marking it working.

## iOSOnAnd tracker

The phone's current page is [Yandex Phone on iOSOnAnd](https://hackios.appaiproxy.com/device/yandex-phone).
Tracker claims must point to public evidence and must match what has actually
been observed.
