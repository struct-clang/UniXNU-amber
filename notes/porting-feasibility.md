# Amber porting feasibility

Research snapshot: 2026-12-05. This is a source review, not a build or device
boot result.

## Platform identity

The live read-only ADB inspection recorded Android platform property `sdm660`,
CPU hardware string `Qualcomm Technologies, Inc SDM630`, and sysfs identity
`soc_id=318`, `machine=SDM630`. The Linux Qualcomm
[SoC ID table](https://lkml.iu.edu/hypermail/linux/kernel/2006.2/08950.html)
maps 318 to SDM630. The [LineageOS Amber README](https://github.com/LineageOS/android_device_yandex_Amber)
also identifies the handset as Snapdragon 630 (`sm630`). Its
[`BoardConfig.mk`](https://github.com/LineageOS/android_device_yandex_Amber/blob/lineage-18.1/BoardConfig.mk)
sets `TARGET_BOARD_PLATFORM := sdm660` and points to `kernel/yandex/sdm660`.
The best current reading is that `sdm660` names the Android BSP platform tree,
while the phone's SoC is SDM630. This interpretation is grounded in those
sources and should be checked against the vendor device tree before assigning
UniXNU SoC ownership.

## UniXNU starting point

The current [UniXNU device registry](https://github.com/UniXNU/UniXNU/blob/main/devices.toml)
contains several SDM660 board references, including the Xiaomi Mi Pad 4
(`clover`), but no SDM630 entry at the time of this review. The public
[`components.toml`](https://github.com/UniXNU/UniXNU/blob/main/components.toml)
has only one component with `scope = "soc"`: `Sm8550Platform`, tied to SM8550.
The ARM64 profile provides generic `ArmDTPlatform`, `ArmCpu`, software AES,
and prelink selections, but no SDM630 platform layer. This means Amber can use
some architecture-level components only after their inputs match; it still
needs a sourced SDM630 shared layer and board-specific integrations. The
Clover source in
`references/clover/` is therefore a nearby platform-family reference, not a
ready Amber board port. Its board file, device tree, drivers, firmware choices,
and results must not be copied as Amber facts.

The upstream snapshot inspected for this pass is UniXNU commit
[`137740473de6ce9026484f69eb3c5d1703cf77ee`](https://github.com/UniXNU/UniXNU/tree/137740473de6ce9026484f69eb3c5d1703cf77ee).
Its ARM64 profile uses 4 KiB pages and the generic `ArmDTPlatform`, `ArmCpu`,
`SoftwareAES`, and `XnuPrelink` components. `ipados-17.7.11-21H461` is a
usable kernel-build candidate: it pins Darwin 23.6.0 and XNU 10063.141.1 and is
the profile used by the Clover reference. It is not yet Amber's selected OS
profile because the userland target has not been specified and the profile
also carries the iPad7,1 product identity. This candidate is enough to start
host-side XNU/ADT scaffolding while keeping the final phone identity separate.

A separate check of the public
[Project-Silicium Device-Binaries index](https://github.com/Project-Silicium/Device-Binaries)
also found no `amber` directory. This is a bounded search of two public
indexes, not proof that no independent Amber or SDM630 firmware work exists.
It does mean this project currently has no identified Amber-specific firmware
bundle or SDM630 UniXNU profile to pin.

The current [Renegade Project supported-device list](https://renegade-project.tech/en/devices)
also lists no SDM630 device. Its listed Qualcomm groups include older and newer
Snapdragon families, but this list is not a complete record of every UEFI
project or historical release. No ready SDM630 UEFI base has been identified
in the sources checked so far.

There is a closer code reference: the public
[edk2-porting/edk2-msm repository](https://github.com/edk2-porting/edk2-msm)
contains a [shared SDM660 configuration](https://github.com/edk2-porting/edk2-msm/blob/master/configs/sdm660.conf)
and board configs for [Clover](https://github.com/edk2-porting/edk2-msm/blob/master/configs/devices/clover.conf)
and [Wayne](https://github.com/edk2-porting/edk2-msm/blob/master/configs/devices/wayne.conf).
Its SDM660 FD base and size are inputs for those builds only. They are not
Amber values and must not be copied into an Amber config without independent
device evidence. This may provide code to compare after controller and
firmware-interface compatibility is established; it is not an SDM630 port.

### SDM660 EDK2 scaffold comparison (2026-12-16)

I inspected the public `edk2-msm` `master` snapshot at commit
[`e1952621`](https://github.com/edk2-porting/edk2-msm/tree/e1952621f419f8db60ed28271264e1b5184c571d).
Its SDM660 DSC shares several independently verified Amber architectural
inputs: eight cores in two clusters, a 19.2 MHz architectural timer with
secure/non-secure physical PPIs 17/18, GICD/GICR bases `0x17a00000` and
`0x17b00000`, CPU vectors at `0x9ff8c000`, UEFI stack at `0x9ff90000` with
size `0x40000`, and framebuffer start `0x9d400000`. The corresponding DSC
values are in
[`sdm660.dsc`](https://github.com/edk2-porting/edk2-msm/blob/e1952621f419f8db60ed28271264e1b5184c571d/Platform/Qualcomm/sdm660/sdm660.dsc#L25-L58);
Amber's matched values come from the live FDT and the active XBL
[`uefiplat.cfg`](./amber-device.md#abl-and-xbl-uefi-structure-host-only-analysis-2026-12-07).
These constants are candidates for shared architectural code, not proof that
the entire SDM660 platform libraries are compatible.

The platform's placement and memory assumptions do not match Amber. Its
[`sdm660.conf`](https://github.com/edk2-porting/edk2-msm/blob/e1952621f419f8db60ed28271264e1b5184c571d/configs/sdm660.conf)
sets FD base/size to `0xce000000`/`0x02000000` (32 MiB); Amber's XBL map
places its UEFI FD at `0x9fc00000` with size `0x00300000` (3 MiB). The SDM660
DSC places a `0x2e000000` DXE pool at `0xa0000000`, whereas Amber's active
XBL config marks `0x94000000`–`0x9d400000` as its 148 MiB conventional DXE
heap. The SDM660
[`PlatformMemoryMapLib.c`](https://github.com/edk2-porting/edk2-msm/blob/e1952621f419f8db60ed28271264e1b5184c571d/Silicon/Qualcomm/sdm660/Library/PlatformMemoryMapLib/PlatformMemoryMapLib.c#L8-L47)
also assigns different HOB ownership to the low RAM, PIL region, display,
firmware-volume, and RAM-partition ranges. Its values cannot safely fill
Amber's missing memory map or firmware package. The public source is a useful
architectural and build-structure scaffold, but Amber needs its own DSC/FDF,
platform libraries, and memory-map implementation based on Amber evidence and
runtime HOB capture before a device-specific UEFI FD can be qualified.

UniXNU's [SoC support guide](https://unixnu.com/porting/soc-support) says to
compare SoC resources and platform operations, then either select a matching
shared SoC repository or create one before finishing the device repository.
The SDM660 Android platform naming makes the Clover and other SDM660 ports useful
comparison material. It does not prove that their controller revisions,
register maps, interrupt wiring, firmware interfaces, or CPU description match
Amber.

## Shared-resource comparison

The public Yandex SDM630 DTS and preserved Clover SDM660 DTS share two important
core resource values:

| Resource | Amber live device tree | Clover SDM660 reference | Readout |
| --- | --- | --- | --- |
| GICv3 | Distributor `0x17a00000/0x10000`, redistributor `0x17b00000/0x100000`, stride `0x20000` | Same bases and compatible | Strong candidate for shared interrupt-controller handling. |
| ARM architectural timer | `19.2 MHz` | `19.2 MHz` | Same timebase value in the Amber live FDT and Clover DTS reference. |
| SDHCI boot storage | `qcom,sdhci-msm-v5`, host `0x0c0c4000`, command queue `0x0c0c5000`, SPIs 110/112, 8-bit bus | Same host and command-queue bases and SPIs 110/112 | Strong reason to inspect the Clover SDHCI register driver; clocks, ICE, and firmware handoff still need Amber evidence. |
| SoC identity | SDM630, msm-id 318 | SDM660, msm-id 317 | Different SoC identifiers; keep the profiles distinct. |
| CPU layout | Eight enabled FDT CPU nodes at MPIDR affinities `0x0–0x3` and `0x100–0x103`, grouped as two four-core clusters; PSCI 1.0 via SMC | SDM660 reference has a different big/little core configuration | Preserve the observed affinities and PSCI method. XNU secondary startup and sleep remain unverified. |

Amber GIC, timer, and storage values above come from the live FDT; the decoded
values are recorded in the [device inspection note](./amber-device.md). Sources:
[Yandex SDM630 DTS](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/sdm630.dtsi),
[Clover SDM660 DTS reference](../references/clover/notes/sources/sdm660/sdm660.dtsi),
and [UniXNU-Lavender's pinned board facts](https://github.com/Chromitsune/UniXNU-Lavender).

Inference: matching GIC and timer values make limited platform-code reuse
plausible. They do not prove that the complete SDM660 profile, PMIC wiring,
memory map, storage controller setup, GPU, or firmware path can be reused.

## Early GIC and timer compatibility

The live Amber timer node's four interrupt tuples are `<1 1 0xf08>`,
`<1 2 0xf08>`, `<1 3 0xf08>`, and `<1 0 0xf08>`. The ARM timer binding orders
these as secure physical, non-secure physical, virtual, and hypervisor physical
timers ([binding](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/timer/arm%2Carch_timer.yaml)).
The third tuple is therefore PPI number 3. For GICv3 this is INTID 19 (PPI
INTIDs occupy 16–31); this is an interpretation of the live FDT and binding,
not a register-level observation.

The pinned XNU startup and UniXNU CPU driver expose two Amber-specific GIC
integration requirements:

| Source path | Verified behavior | Amber consequence |
| --- | --- | --- |
| UniXNU `ArmCpu` at the pinned UniXNU snapshot | The upstream normal GIC ISR enables PPI 27 and routes INTID 27 to `rtclock_intr()`; the optional sleep wake loop also uses 27. Sleep defaults off. The Amber adapter draft selects INTID 19 for SDM630 in both the enable mask and ISR. | The INTID 19 adapter now compiles into the SDM630 Make-built kernel. Runtime dispatch and the sleep path are still unverified; keep sleep disabled. |
| Pinned XNU `xnu-10063.141.1` (source commit `d8b80295118ef25ac3a784134bcf95cd8e88109f`), `pexpert/arm/pe_fiq.c` | Under `HAS_GIC_V3`, `pe_init_fiq()` looks up `/arm-io/gic`, expects four 64-bit `reg` cells, panics if the node is absent, and configures/enables PPI 27 in Group 0. `PE_init_cpu()` calls it; CPU initialization calls `PE_init_cpu()`. | The Amber GIC patch adds `/arm-io/intc` fallback and uses the live timer INTID 19. The SDM630 build enables `HAS_GIC_V3`; the patch and target path are now host-built. |

The later `ArmCpu::wakeRedistributor()` path writes `0xffffffff` to the local
SGI/PPI `IGROUPR0`, assigning all local interrupts to Group 1, and its normal
timer setup enables the selected PPI before enabling `ICC_IGRPEN1_EL1`. The
source-level path therefore moves timer handling from early Group 0 setup to
the driver's normal Group 1 handler, but the transition has not been observed
on Amber.

A linked-object inspection caught and fixed a mask error in the first GIC
patch draft. The inherited mask `0x81ffffff` leaves bit 19 set, which assigns
INTID 19 to Group 1 even though `pe_init_fiq()` enables Group 0. The SDM630
branch now writes `0x81f7ffff` before enabling bit 19. `pe_fiq.o` disassembly
shows that exact mask and `1 << 19`; the ArmCpu archive's SDM630 branch selects
19 in both its enable and dispatch paths. This establishes the intended static
configuration, not interrupt delivery or group-transition behavior on the
handset.

`ArmDTPlatform::createDeviceNubs()` publishes every `/arm-io` child. The
current Amber ADT uses a single `/arm-io/intc` node, and the patched early XNU
lookup accepts that name; no duplicate `gic` alias is needed. Platform
configuration and GIC MMIO behavior remain runtime questions.

The live GICv3 node places GICR at `0x17b00000` with size `0x100000`, and the
binding's `redistributor-stride` is `0x20000`. Eight frames of `0x20000`
exactly fill `0x100000`, one per CPU. `find_gicr_pe_base()` walks frames by
`GICR_PE_SIZE = 0x20000`, reads `GICR_TYPER`, and matches the top affinity bits
against MPIDR AFF1|AFF0, so `0x0–0x3` and `0x100–0x103` each map to a frame.
That is a source/FDT geometry check only: the redistributors' actual affinity
values, `GICR_WAKER` state, and PPI configuration are unverified on the phone.

The timer tuple order and PPI range follow the Linux
[ARM timer binding](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/timer/arm%2Carch_timer.yaml)
and [GIC binding](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/interrupt-controller/arm%2Cgic.yaml).
The binding's recommendation for PPI 27 on some platforms is not evidence that
Amber uses 27; the live Amber FDT specifies PPI 3.

The drafts [`amber-xnu-gic-v3.patch`](../drafts/amber-xnu-gic-v3.patch) and
[`amber-armcpu-virtual-timer.patch`](../drafts/amber-armcpu-virtual-timer.patch)
pass dry-run checks against clean copies of the pinned XNU and ArmCpu source.
They are represented in the disposable SDM630 source/component worktree and
were included in the successful Make link recorded below. They are also part of
the repo-local `pipeline/` series, which now runs the full `unixnu build
kernel` pipeline; see
[Normal UniXNU pipeline with SDM630 selection](#normal-unixnu-pipeline-with-sdm630-selection).
That pipeline result is still host-only and does not establish interrupt
delivery on Amber.

## SDM660 EDK2 reference limits

The checked [`edk2-msm` snapshot](https://github.com/edk2-porting/edk2-msm/tree/e1952621f419f8db60ed28271264e1b5184c571d),
commit `e1952621` from 2026-03-07, has a `Silicon/Qualcomm/sdm660` package and
no `Silicon/Qualcomm/sdm630` directory. Its
[`sdm660.conf`](https://github.com/edk2-porting/edk2-msm/blob/e1952621f419f8db60ed28271264e1b5184c571d/configs/sdm660.conf#L1-L2)
sets `FD_BASE=0xCE000000` and `FD_SIZE=0x02000000`. Those values belong to
that build configuration; they do not match the stock XBL candidate UEFI FD
at `0x9FC00000/0x00300000` and are not Amber settings.

The SDM660 package's
[platform memory map](https://github.com/edk2-porting/edk2-msm/blob/e1952621f419f8db60ed28271264e1b5184c571d/Silicon/Qualcomm/sdm660/Library/PlatformMemoryMapLib/PlatformMemoryMapLib.c#L21-L30)
also encodes its own PIL, display, FV, heap, and firmware regions. For
example, its `PIL_REGION` begins at `0x8BF00000`, unlike Amber's live modem,
ADSP, MBA and buffer reservations, and its `FV Region` is 4 MiB while stock
XBL's embedded candidate is 2 MiB. The package's eight-CPU setting is only a
count and does not establish Amber's CPU topology. Together with the matching
live GIC and timer values, this makes the EDK2 package a useful code reference
for review, but its memory map, firmware-volume addresses, and device settings
must not be copied. An Amber-specific SDM630 layer or individually verified
shared components are still needed before an Amber board configuration is
ready.

## Reference-port comparison

| Port | Why it is useful | Important difference or limit |
| --- | --- | --- |
| [UniXNU-Lavender](https://github.com/Chromitsune/UniXNU-Lavender) | Phone form factor, eMMC storage, 4 GB memory, and an SDM660 Android platform family. Its README reports the UEFI and UniXNU boot chain plus a fixture payload passing on its phone. | It is a Snapdragon 660 with Cortex-A73 and Cortex-A53 cores; its README lists real XNU handoff as a later phase. It does not establish an iOS boot or compatibility with Amber's Snapdragon 630. |
| [UniXNU-Clover](https://github.com/qine233/UniXNU-clover) | Detailed SDM660-family reference code for memory, eMMC, display, and early XNU work. | Xiaomi tablet board, panel, touch, firmware and CPU assumptions differ. Existing results are Clover-only. |

The Lavender README is explicit about the stage boundary: the UEFI/UniXNU
fixture passes on its hardware, while the real XNU handoff remains a later
roadmap item. It is the strongest phone-shaped code reference found so far, but
not proof that iOS runs on Amber.

## Amber Android kernel source

The public Yandex kernel branch `lineage-17.1` provides more precise board
leads:

| Source | Finding |
| --- | --- |
| [`lineageos_Amber_defconfig`](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm64/configs/lineageos_Amber_defconfig) | Enables `CONFIG_ARCH_SDM630`, `CONFIG_MACH_YANDEX_AMBER`, and the Himax I²C touchscreen driver. |
| [Qualcomm DTS Makefile](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/Makefile) | Maps `CONFIG_MACH_YANDEX_AMBER` to `yandex-sdm630-mtp.dtb`. |
| [Yandex SDM630 MTP DTS](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/yandex/sdm630-mtp.dtsi) | Defines `himax,hxcommon` on I²C address `0x48`, 1080 × 2160 coordinates, IRQ GPIO 67, reset GPIO 66, and the preferred HX83112A Truly panel. |
| [Yandex panel DTSI](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/yandex/sdm630-mdss-panels.dtsi) | Includes `dsi-panel-hx83112a-truly-1080p-video.dtsi`. |

A separate [SourceForge source archive](https://sourceforge.net/projects/lineageos-17-1-amber/files/CompileLineageOS17-1-Amber-v1.tar.gz/) is listed at 3.1 GB and was uploaded on 2026-06-20. Its associated [code page](https://sourceforge.net/p/lineageos-17-1-amber/code/ref/main/) reports no commits. This is a lead for comparing a later build tree, not a source pin for the 2020 OTA; its contents have not been downloaded or matched to the installed kernel.

The live Android input name `himax-touchscreen`, I²C device `4-0048` bound to
`himax_tp`, and its 1080 × 2160 coordinate range agree with this source. A
read-only dump of the live flat device tree reports compatible values
`qcom,sdm630-mtp`, `qcom,sdm630`, and `qcom,mtp`, which confirms the MTP tree
family. The live Linux boot arguments select its HX83112A Truly 1080p video
configuration. This still does not establish the physical panel or Himax
assembly variant. Treat these GPIO and panel values as source-backed
candidates for review, not yet as Amber UniXNU board settings.

The installed Android build reports `ro.lineage.version` as
`Optimized-LineageOS-17.1-20200724-Version` and the running kernel as
`4.4.206-Amber@aosp+`. The `DevelopedInside` `lineage-17.1` mirror branch
points to commit
[`612b7ce2`](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/tree/612b7ce2c1039b9a099a417e33fa6a4e6ac44dca),
dated 2020-04-06. A later publicly accessible commit,
[`a054ec2`](https://github.com/LineageOS/android_kernel_yandex_sdm660/commit/a054ec2ac9b403ea9ae0bd3501471726c640d749),
has `612b7ce2` as its direct parent and was committed 2020-06-17; it changes
the camera OIS userspace-copy path. Its Makefile still declares 4.4.205, and
its Amber defconfig still sets `CONFIG_LOCALVERSION="-lineageos"`. The
canonical `LineageOS` `lineage-17.1` ref currently resolves to
`33abb692`, a commit authored in 2019 and committed on 2021-03-19; its
Makefile also declares 4.4.205. The later June 2020 SHA is an intermediate
public board snapshot, not that ref's tip. These public sources are useful board
references, but none matches the installed 4.4.206 release or its
`-Amber@aosp+` suffix. A derivative, private source tree, or local build change
is possible; no exact source commit has been established.

A current remote-reference check of the public `vm03` and `Igor1974` mirrors
found only older Amber branches whose Makefiles report 4.4.181, with no
public 4.4.206 Amber branch in those mirrors. For example, their
[`android-9.0`](https://github.com/vm03/android_kernel_yandex_sdm660/blob/android-9.0/Makefile)
and
[`lineage-16.0`](https://github.com/Igor1974/android_kernel_yandex_sdm660/blob/lineage-16.0/Makefile)
trees report 4.4.181. This check is bounded to those public repositories and
does not rule out an unpublished build tree or another mirror.

A separate [SourceForge Amber project](https://sourceforge.net/projects/lineageos-17-1-amber/files/)
lists `CompileLineageOS17-1-Amber-v1.tar.gz` (3.1 GB, uploaded 2026-06-20).
That project's [Code page](https://sourceforge.net/p/lineageos-17-1-amber/code/)
reports no commits. The listing does not tie the later archive to the July
2020 ROM or give a source manifest, so its contents remain an unverified lead
rather than evidence for the running kernel's source revision. I did not
download the 3.1 GB archive. Before treating it as a match, inspect its
device/kernel manifests and compare the kernel Makefile, defconfig, and source
history against the 4.4.206 binary.

## Boot-chain implications

Fastboot on the live handset reports `kernel: uefi`. This confirms that the
bootloader exposes that variable; by itself it does not establish how a custom
UEFI image must be loaded, the physical firmware-volume address and size,
support for `fastboot boot`, or compatibility with a UniXNU image.

The running Android properties report `ro.boot.bootdevice=c0c4000.sdhci` and
`ro.boot.slot_suffix=_b`, consistent with the live eMMC host at `0x0c0c4000`
and active slot B. The by-name `boot_b` link resolves to
`/dev/block/mmcblk0p13`. The initial unprivileged read was denied, but after
the user enabled ADB root the complete partition was read and compared with
the matching OTA image. Its 64 MiB contents are that exact 48,934,912-byte
image followed by 18,173,952 zero bytes. The active partition SHA-256 is
`f7dc2fd64334148603d524e538cc8c8eab8ef163afa775e6ec5177468a758d6e`.
After the read, `adb unroot` returned ADB to UID 2000 (`shell`).
`ro.boot.dtb_idx` and `ro.boot.dtbo_idx` are empty, and the exposed by-name
list has no `dtbo` entry; neither observation excludes a bootloader FDT
fixup.

### Matching Android 10 OTA boot image

The public [Amber SourceForge directory](https://sourceforge.net/projects/amber-unofficial/files/10/)
lists `lineage-Optimized-LineageOS-17.1-20200724-Version.zip`, dated
2020-07-24. That package name exactly matches the live
`ro.lineage.version`. Its boot partition was reconstructed from ranged OTA
payload data without downloading the full package; the reconstructed image's
SHA-256 `a576d81d16a91948583a6fdbbec7ddc8a736669307e294d9a9b79af1d3374e22`
matches the `new_partition_info` digest in the OTA manifest. The
reconstructed kernel reports `4.4.206-Amber@aosp+` and build time
`Thu Jul 23 22:45:34 MSK 2020`, matching the phone's live `uname -r` and
`uname -v`. The Android boot image uses header version 0 and 4096-byte pages;
its kernel and ramdisk are 38,489,060 and 10,434,460 bytes respectively.
Its embedded kernel configuration sets
`CONFIG_ARCH_SDM630=y`, `CONFIG_MACH_YANDEX_AMBER=y`, and
`CONFIG_LOCALVERSION="-Amber@aosp"`.

Scanning the reconstructed kernel image found 79 valid FDT blobs and one
matching Amber model and compatible tuple: `Qualcomm Technologies, Inc. SDM
630 PM660 + PM660L MTP`, `qcom,sdm630-mtp`, `qcom,sdm630`, and `qcom,mtp`.
Its reserved-memory nodes use splash `0x9d400000/0x023ff000` and DFPS
`0x9f7ff000/0x1000`, matching the Yandex base DTS and XBL's 36 MiB display
span. The exact build property, kernel release/build time, configuration, and
unique matching model, and the byte-for-byte active-partition comparison
confirm this OTA as the installed boot image. The stored FDT candidate is
therefore identified. The live `/sys/firmware/fdt` has the same model and
compatible tuple, but its splash size differs. A complete diff of the
`/reserved-memory` section shows that the splash node's `reg` size is the only
difference from the stored DTB; every other reserved-memory `reg` property
matches.

The live FDT reports splash `0x9d400000/0x02300000` and DFPS
`0x9f7ff000/0x1000`. The size change exposes
`0x9f700000–0x9f7fefff` (`0x000ff000`) between the splash node and DFPS. The
live `/proc/iomem` classifies the containing range
`0x94b00000–0xafffffff` as System RAM, and the kernel log confirms the 35 MiB
splash and final 4 KiB DFPS reservations. Therefore Android manages this gap
as System RAM after handoff. Static analysis of the active ABL `LinuxLoader`
confirms a pre-kernel `UpdateSplashMemInfo` routine that reads the
`DisplaySplashBufferInfo` UEFI variable and replaces the address and size cells
in `/reserved-memory/splash_region/reg`. The matching public Qualcomm
implementation is pinned in [`amber-device.md`](amber-device.md). This makes
the variable's framebuffer size the leading explanation for the 35 MiB node,
but no runtime ABL log confirms that this routine succeeded on the captured
boot or what size it received. The gap's ownership before handoff remains
unknown; do not reuse it for UniXNU without the pre-handoff memory map.

The active XBL and ABL images are the supplied stock `xbl.img`/`abl.img`
followed by zero padding to their partition sizes. The XBL embedded
`[MemoryMap]` config labels `0x9d400000/0x02400000` as
`MEM_RES` and uses `AddMem` to add it to the firmware handoff data. This
indicates that the XBL build intends the full 36 MiB display interval to be
reserved before the OS starts. The stored Android FDT fills that span with
splash plus the DFPS page; the live FDT and Linux `/proc/iomem` leave almost
1 MiB of it available to Linux. The active ABL's `UpdateSplashMemInfo` routine
provides a concrete pre-kernel fixup that rewrites the splash range from a UEFI
variable. Its runtime success, the variable's value, and the live UEFI HOB
remain unknown, so the static XBL config is evidence of intent rather than a
runtime map.

The later public board-specific source implements `/sys/firmware/fdt` as a
read of `initial_boot_params` and CRC-checks the blob before exposing it
([`drivers/of/fdt.c` at `a054ec2`](https://github.com/LineageOS/android_kernel_yandex_sdm660/blob/a054ec2ac9b403ea9ae0bd3501471726c640d749/drivers/of/fdt.c#L1195-L1219)).
That supports an earlier UEFI/ABL edit to the FDT before Linux exposes it.
Since the public source is 4.4.205 and the installed kernel is 4.4.206, it does
not independently identify which DTB source or confirm the runtime fixup.

The 2026-12-16 `dmesg` also contains
`mdss_mdp_splash_parse_dt: splash mem child node is not present`. In the
closest public Yandex source, that message is emitted when the current
framebuffer node lacks its nested `qcom,cont-splash-memory` node. The handler
only emits the follow-up "no rsvd mem found" error when continuous splash is
enabled for that framebuffer; otherwise it clears the error and returns. The
log does not identify which framebuffer produced it, and the captured log has
no such follow-up error. Treat it as a generic framebuffer probe message, not
evidence that the primary panel's splash node was changed or ignored
([source at `612b7ce2`](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/612b7ce2c1039b9a099a417e33fa6a4e6ac44dca/drivers/video/fbdev/msm/mdss_mdp_splash_logo.c#L645-L710)).

UniXNU's documented device flow still builds a device-specific Mu-Silicium
firmware volume and packages it with BootShim, a firmware device tree and a
payload ramdisk in an Android boot image. That flow needs verified board
values for the runtime firmware base and size, boot-image header settings and
memory reservations, as well as firmware services for display, input and
payload storage. The supplied stock package contains an XBL ELF with a
checksum-valid UEFI firmware volume. A read-only hash comparison confirms the
active phone slot `xbl_b` is exactly the package's `xbl.img` plus zero padding
to the partition size; inactive `xbl_a` was not checked. The package's stock
`boot.img` uses Android boot header version 1 and 4096-byte pages. Its header
addresses are `kernel_addr=0x8000`, `ramdisk_addr=0x01000000`,
`second_addr=0x00f00000`, and `tags_addr=0x00000100`; with the XBL `Kernel`
base `0x80000000`, these imply kernel `0x80008000`, ramdisk `0x81000000`, and
tags `0x80000100`. The base is inferred from the XBL map, not stored in the
header. That is a packaging reference, not confirmation of the required
settings for a custom image. The active Android 10 boot image is verified separately against the
matching 2020 OTA described above. The package does not provide an
Amber-specific Mu-Silicium volume or prove which stock firmware services can
be reused.

The stock `boot.img` kernel area is an `Image.gz-dtb` container: one
`11,545,966`-byte gzip member followed by 111 concatenated FDTs. Twenty-one
carry `qcom,msm-id` `0x13e` (SDM630), and five are the SDM630 MTP family. One
candidate's model string matches the live phone's model exactly; all five give
splash `0x9d400000/0x023ff000` and DFPS `0x9f7ff000/0x1000`. The bootloader
selects an appended DTB by the `qcom,msm-id`/`qcom,board-id`/`qcom,pmic-id`
triple; the extracted binary contains `Exact DTB match found. DTBO search is
not required`, which explains why `dtb_idx` is empty. This confirms the stock
package's MTP display-memory layout and agrees with the Yandex base DTS and
XBL reservation. It does not identify the exact tree loaded by the current
Android 10 system (the active boot image is a different build), and the
candidates were parsed in memory rather than saved as vendor files.

The active `abl_b` partition is a signed 32-bit ARM ELF whose payload is a
UEFI firmware volume. It decompresses (EDK2 LZMA) to an AArch64
`QcomModulePkg/Application/LinuxLoader` debug build. Its
`ShutdownUefiBootServices` routine calls `gBS->GetMemoryMap` and
`gBS->ExitBootServices`, asserts on a non-null HOB list, and locates an
`EFI_RAMPARTITION_PROTOCOL`; it also prints `Memory Base Address`,
`Kernel Load Address`, `Ramdisk Load Address`, and `Device Tree Load Address`.
A closely related public Qualcomm EDK2
[`BootLinux.c`](https://github.com/SHIFTPHONES/android_bootable_bootloader_edk2/blob/sos-3.x/QcomModulePkg/Library/BootLib/BootLinux.c)
shows how those addresses are chosen: `BaseMemory` comes from the RAM
partition table, `KernelLoadAddr = BaseMemory | PcdGet32(KernelLoadAddress)`, and
`KernelEndAddr = BaseMemory + PcdGet32(RamdiskEndAddress)`, after which the
ramdisk and DTB are placed downward from that end. The boot-image header's
`kernel_addr`/`ramdisk_addr`/`tags_addr` are not read. This establishes that
the stock chain is XBL -> embedded UEFI DXE -> `LinuxLoader`, that a pre-handoff
`GetMemoryMap()` exists, and that the header addresses are legacy hints rather
than the runtime layout. It does not provide the runtime descriptor list or
the exact PCD values. Details and hashes are in
[`amber-device.md`](amber-device.md#abl-and-xbl-uefi-structure-host-only-analysis-2026-12-07).

The active `xbl_b` image also yields the full 14-row `[MemoryMap]` table,
recorded in [`amber-device.md`](amber-device.md#local-stock-firmware-package-inspection).
It is the `uefiplat.cfg` file embedded in the XBL UEFI firmware volume, not a
runtime HOB. Its `MemoryType` column gives the configured post-handoff intent:
`DXE Heap` is `Conv` (free), `FV Region`/`UEFI FD`/`SEC Heap`/`CPU Vectors`/
`MMU PageTables`/`UEFI Stack` are `BsData` (freed at `ExitBootServices`),
`Kernel`/`SMEM`/`ABOOT FV` are `Reserv`, `Display Reserved` is `LdData`, and
`DBI Dump`/`Log Buffer`/`Info Blk` are `RtData`. The table reserves the 36 MiB
display interval, a 3 MiB `UEFI FD` at `0x9fc00000`, and a 148 MiB DXE heap at
`0x94000000`, but it does not list the live modem/ADSP/pil/buffer nodes, and
the ADSP node's `0x92a00000/0x01e00000` overlaps the first 8 MiB of that DXE
heap. That overlap is direct evidence that later stages re-carve the XBL map;
it must not be treated as the final pre-handoff layout. The live device tree
reports RAM banks `0x80000000/0x80000000` and `0x100000000/0x7e4c0000`
(base/size). Its WLAN
guard/MSA regions occupy `0x85600000–0x857fffff`, and
`removed_region0@85800000` follows exactly at the end of the XBL kernel range.
The live modem, ADSP, pil-MBA and buffer reservations run consecutively from
`0x8ac00000` to `0x94afffff`, where Linux System RAM resumes. These boundary
matches support the XBL map's address region and explain several Linux RAM
holes, but they do not capture the UEFI HOB.

The public Yandex `lineage-17.1` SDM630 base DTS defines a
`0x023ff000` splash range plus a 4 KiB DFPS range, exactly filling XBL's
`0x02400000` display reservation. The live tree on this phone instead reports
`0x02300000` for splash and the same 4 KiB DFPS range, leaving `0x000ff000`
between them. A read-only live-tree dump confirms compatible values
`qcom,sdm630-mtp`, `qcom,sdm630`, and `qcom,mtp`, but these do not identify the
exact source revision.

Public Qualcomm snapshots offer a plausible source-layering clue. A
[Google kernel SDM630 DTS change](https://android.googlesource.com/kernel/msm.git/%2B/e38998faf70429357419a02f5850ceefe9e887b6%5E1..e38998faf70429357419a02f5850ceefe9e887b6/)
changed a 36 MiB splash region to `0x023ff000` plus the final 4 KiB DFPS
page; the public Yandex base DTS has that layout. A separate
[AOSP SDM660 common DTS snapshot](https://android.googlesource.com/kernel/msm-extra/devicetree/%2B/refs/tags/android-s-v2-beta-1_r0.5/qcom/sdm660.dtsi#439)
uses a `0x02300000` splash range and a 1 MiB DFPS region at `0x9f700000`.
The live tree combines the 35 MiB splash size seen in that SDM660 snapshot
with the final-page DFPS address seen in the newer SDM630 layout. This is
consistent with differing source layering, source revision, or an overlay;
the exact selected appended DTB is unknown. The matching-model DTB candidate
in the user-provided stock `boot.img` has the Yandex base-DTS layout, so that
stock image alone does not explain the live difference. Active ABL disassembly
now identifies `UpdateSplashMemInfo`, which can explain the 35 MiB size by
copying the `DisplaySplashBufferInfo` framebuffer size into the live FDT; its
runtime input and success are not captured. The `0x000ff000` gap has no named
reserved-memory node. Android reports it as System RAM after handoff; that
does not establish ownership during the earlier UEFI/ABL handoff.

The kernel exposes `/sys/firmware/fdt` but no `/sys/firmware/efi` memory-map
directory, so no runtime UEFI memory map/HOB was available to compare. The
configured pre-handoff map is nevertheless now sourced: `uefiplat.cfg` defines
each DDR region's base, size and post-handoff `MemoryType`, and the active
`xbl_b` embeds the UEFI DXE core at `0x9fc00000`. The embedded config's SHA-256
matches the public Qualcomm SDM660 `uefiplat.cfg` exactly. Its adjacent
`RamPartitionTableLib` source reads the SMEM RAM partition table and adds
system-memory SDRAM entries as `EfiConventionalMemory`, which supports a
dynamic source for conventional ranges beyond the static rows. The active
SMEM contents, runtime DXE allocations, and exact `GetMemoryMap()` descriptor
list remain unknown. Android reports 3,830,440 kB total
memory and 163,840 kB CMA. Keep the configured values as board candidates
until a runtime capture confirms them; do not use them as final board
constants. See the
[Yandex SDM630 base DTS](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/sdm630.dtsi#L408-L415).
The package also contains `YandexPhone1` identity strings and an `8710` build
path, broadly consistent with the phone's earlier fastboot version `8710-01`.
See the official
[UEFI firmware integration guide](https://unixnu.com/porting/uefi-firmware)
and [bring-up stages](https://unixnu.com/porting/bring-up).

A 2026-12-06 read-only session re-read the live FDT at the same SHA-256 and
captured the previous boot's pstore console. The console's five dynamic CMA
pools explain the two otherwise unassigned memblock ranges: `adsp_region`
8 MiB at `0xf6400000`, `qseecom_region` 20 MiB at `0xf6c00000`,
`secure_region` 92 MiB at `0xf8000000` and `linux,cma` 32 MiB at `0xfdc00000`
fill `0xf6400000–0xffbfffff`, while `venus_fw_region` 8 MiB at `0x9f800000`
plus the 4 KiB `dfps_data_mem` page at `0x9f7ff000` fill
`0x9f7ff000–0x9fffffff`. This confirms the `0x000ff000` display gap is System
RAM after handoff, but it remains a Linux allocation record rather than a
pre-handoff UEFI descriptor. The same log reports the boot CPU as physical
`0x100` with MIDR `0x51af8014`, all eight MIDRs as implementer `0x51`, part
`0x801`, revision `4`, `All CPU(s) started at EL1`, the GIC system-register CPU
interface, PSCIv1.0 with standard v0.2 IDs over SMC, and the 19.20 MHz
architected timer. The boot CPU lying in Affinity1 group 1 is direct evidence
that firmware starts a cluster-1 core; it does not validate XNU's
secondary-start path.

The matching OTA's embedded kernel configuration also has no enabled
`CONFIG_EFI` entry; the live Android kernel exposes no `/sys/firmware/efi`
directory. Therefore Android cannot provide a retrospective copy of the
firmware's UEFI memory map through this kernel interface. UEFI specifies that
the loader obtains the current map with `GetMemoryMap()` before calling
`ExitBootServices()`; after that handoff, the boot-services map is no longer
available as a callable firmware service. See the official
[UEFI Boot Services specification](https://uefi.org/specs/UEFI/2.10/07_Services_Boot_Services.html).
The UniXNU integration guide requires a device-specific Mu-Silicium firmware
volume and BootShim with the firmware base and exact size. A later safe
diagnostic should therefore call `GetMemoryMap()` in the UEFI loader before
the OS handoff and record only the descriptor types and ranges. Whether the
stock ABL can launch a standalone diagnostic EFI application, and what
display or serial path it would have, is not established. The candidate
`0x9fc00000/0x00300000` XBL FD range is evidence for a comparison, not a
verified UniXNU firmware placement.

The bootloader variable is encouraging because it suggests a UEFI-based
interface in the stock boot chain, but it does not remove the need for an
Amber-specific firmware port. The first kernel-port milestone is a host-built
XNU kernel and generated ADT using a pinned UniXNU revision, a selected OS
profile, and a sourced SDM630 layer. A boot image comes later, once its firmware
volume path, memory reservations, and Android header inputs are established.
Nothing has yet been booted through `fastboot boot` on this device.

## Current conclusion

| Question | Finding |
| --- | --- |
| Is there an Amber-specific UniXNU port? | None found in the current UniXNU device registry. |
| Is there a documented SDM630 UniXNU profile or Amber firmware bundle in the checked indexes? | No. The current UniXNU registry has no SDM630 entry, and its only explicit SoC-scope component is SM8550-specific. The Project-Silicium Device-Binaries index has no Amber directory, and the Renegade Project device list has no SDM630 device; independent work may exist elsewhere. |
| Is there a nearby EDK2 source to compare? | Yes. edk2-porting/edk2-msm has SDM660 shared configuration plus Clover and Wayne board configs. It is comparison material only until SDM630 compatibility and Amber firmware inputs are verified. |
| What does the live phone report for its SoC? | `soc_id=318`, `machine=SDM630`; the CPU hardware string also says SDM630. |
| What panel/touch source is selected for Amber Android? | The live boot arguments select HX83112A Truly 1080p video configuration; the physical panel and Himax assembly variants remain unconfirmed. |
| Which bootloader partitions are exposed by name? | `xbl_a`/`xbl_b` and `abl_a`/`abl_b`; no standalone `uefi` label. Active `xbl_b` matches the package image plus zero padding; `xbl_a` was not checked. |
| Can ADB read those partitions as root? | Yes. Root ADB was used for read-only XBL and active `boot_b` checks, then `adb unroot` returned adbd to UID 2000. |
| Does the active boot image match the public OTA? | Yes. All 48,934,912 OTA boot bytes match `boot_b`; the remaining 18,173,952 bytes of the 64 MiB partition are zero. |
| Can fastboot fetch the active XBL for comparison? | No. With slot `b` active, `fastboot fetch xbl_b` returned `Device does not support fetch command`; no partition data transferred. |
| What does fastboot report? | Product `Yandex_Phone`; `kernel: uefi`; `unlocked: yes`, `secure: yes`; A/B slots with B active; both boot partitions are 64 MiB. The kernel variable alone does not prove a custom UEFI or UniXNU boot path. |
| Does the `kernel: uefi` variable mean UniXNU can boot now? | No. An Amber Mu-Silicium firmware volume, matching BootShim and boot-image inputs, board device tree and payload path remain unbuilt. |
| Is the SDM660 reference directly reusable? | Unknown. The Android BSP shares an `sdm660` label, but Amber's device sources identify Snapdragon 630. Hardware compatibility has not been established. |
| Is an Amber `board.toml` ready to write? | No. The official workflow requires a pinned SoC source, board DTS and completed hardware inputs. Amber still lacks the SDM630 shared layer and pre-handoff memory map; the 2026-12-06 and 2026-12-16 pstore/memblock captures narrow the post-handoff layout but not firmware ownership, so values must not be copied from Clover or SDM660 EDK2. |
| Has UniXNU booted on Amber? | No. No Amber image exists yet, and `fastboot boot` has not been tried. |
| Is the handset currently available over ADB? | A read-only session on 2026-12-16 confirmed Android and `adb root`; earlier read-only sessions on 2026-12-02, 2026-12-05, and 2026-12-06 also confirmed the device. No serial, account, or location data is retained here. |

## Pre-handoff UEFI map capture path

The pinned UniXNU loader obtains the firmware map with `gBS->GetMemoryMap()`
in `drivers/DarwinBoot/DarwinBootPkg/Driver/DarwinBoot.c`. Its last map query
is immediately before `ExitBootServices()`; the loader retries if firmware
rejects the map key. In normal operation it prints only a derived list of
excluded ranges when the input ADT contains
`/chosen/darwinboot-memory-excluded`. Those ranges combine all non-usable
descriptors and gaps, so they do not retain each EFI memory type.

The selected iPadOS 17.7.11/XNU 10063 profile does not include UniXNU's
`window-memory-excluded-ranges` XNU patch (that patch is in the separate
macOS 27.3/XNU 12377 profile). Therefore enabling the loader's exclusion-table
property and then transferring control to the selected XNU would not be a safe
memory-map diagnostic. The loader itself can derive the exclusion table, but
XNU would not honor it.

The opt-in DarwinBoot map-probe draft prints each descriptor's type, start,
page count and attributes immediately after the final successful
`GetMemoryMap()`, then returns through its existing `Fail` path before
`ExitBootServices()`. This keeps firmware in control and does not enter XNU.
The printed data is a point-in-time map snapshot; console output may change
later map state, so it must not be described as the exact map accepted by a
subsequent `ExitBootServices()`. Static review of the loader source confirms a
lookup path through
`EfiGetSystemConfigurationTable(&gEfiHobListGuid)`; its existing
`DarwinHobListSize()` helper bounds parsing to 16 MiB, but only the payload
input path uses it today. This establishes that a pointer can be queried when
the firmware publishes the configuration table, not that Amber publishes it
or what its HOBs contain. The separate
[`drafts/darwinboot-hob-map-probe.patch`](../drafts/darwinboot-hob-map-probe.patch)
adds bounded HOB/resource-descriptor printing (16 MiB list bound, 256-entry
limit) to the existing probe's abort-before-`ExitBootServices()` path. It
applies cleanly after the map-probe patch in a disposable source copy. On
2026-12-16, both patches were applied to a disposable copy of UniXNU commit
`137740473de6ce9026484f69eb3c5d1703cf77ee` and built using the public
`microsoft/mu_basecore` `release/202608` branch at commit
`1a0108e7ed22cdfe77f9f08fd9fd9510bf92680f`. The build command was
`build -p DarwinBootPkg/DarwinBoot.dsc -a AARCH64 -b DEBUG -t CLANGPDB -n 8`.
It produced a 38,912-byte AArch64 EFI boot-service driver (SHA-256
`3e64a543c81d06977afff32746edd287986646d52c75b7d8fcf0d0214649e919`); its
UTF-16 strings include the map and resource-HOB output. No source was changed
in the parent checkout, and no tests or phone operations were run. This
confirms build compatibility only: the diagnostic has not run in firmware or
on Amber, and its point-in-time map may change after printing. A supported
non-persistent launch path for the UniXNU firmware/payload is still required.
The
unapplied implementation draft is
[`drafts/darwinboot-memory-map-probe.patch`](../drafts/darwinboot-memory-map-probe.patch).

## Amber UEFI launch path review (2026-12-16)

The compiled DarwinBoot probe is a UEFI boot-service driver, not a standalone
EFI application or boot image. The documented UniXNU path packages BootShim
and a UEFI firmware volume into the Android boot-image kernel field, then
starts UniXNU and DarwinBoot from that firmware. The tracked
[`pipeline/device/board.toml`](../pipeline/device/board.toml) is explicitly a
host-only probe and has no `[firmware]` or `[bootimg]` configuration. The
current upstream [Mu-Silicium device status](https://github.com/Project-Silicium/Mu-Silicium/blob/main/Status.md)
has no Amber or SDM630 entry. These facts explain why the compiled driver
cannot yet be launched from the current project artifacts. It does not show
that `fastboot boot` itself is unavailable: a one-shot boot can be assessed
after a device-specific firmware volume, UniXNU configuration, payload and
Android boot image are assembled and inspected. No boot image has been built
from this probe, and no special-mode reboot or device boot was attempted.

## Open porting checklist

| Item | Status | Next concrete step |
| --- | --- | --- |
| Exact active Android DTB/DTBO source | Active `boot_b` exactly matches the matching OTA image. Its embedded Amber FDT is confirmed; the live FDT changes only the splash `reg` size. `dtb_idx`/`dtbo_idx` remain empty. The stock boot image's kernel is an `Image.gz-dtb` container: one 11.5 MB gzip member followed by 111 concatenated FDTs, including the live `Qualcomm Technologies, Inc. SDM 630 PM660 + PM660L MTP` / `qcom,sdm630-mtp` model. The bootloader selects an appended DTB by matching the `qcom,msm-id`/`qcom,board-id`/`qcom,pmic-id` triple and then fixes it up, rather than reading a `dtbo` partition; that is why `dtb_idx` is empty. The active ABL statically contains the matching Qualcomm `UpdateSplashMemInfo` flow, which updates the splash `reg` from `DisplaySplashBufferInfo`. | Capture the pre-kernel ABL log or FDT to prove that the routine succeeded and identify the selected DTB and runtime framebuffer size. |
| Ownership of the `0x000ff000` display gap | Verified as System RAM by Android `/proc/iomem` after handoff. `uefiplat.cfg` marks the whole 36 MiB display span `LdData`. The active ABL can shorten the splash node using its `DisplaySplashBufferInfo` variable, but the live UEFI HOB and pre-handoff owner of the released tail are unknown. | Capture the runtime `GetMemoryMap()` and HOB descriptors around `UpdateSplashMemInfo()` to see whether the gap remained reserved or became available before `ExitBootServices()`; do not treat post-handoff classification as pre-handoff evidence. |
| Runtime UEFI memory map/HOB | Android does not expose it (`CONFIG_EFI` disabled; `/sys/firmware/efi` absent). The configured map is now sourced from `uefiplat.cfg` in the XBL UEFI volume: 14 DDR regions with `Conv`/`Reserv`/`BsData`/`LdData`/`RtData` types, plus the MMIO register map. The active `abl_b` is a UEFI `LinuxLoader` debug build that calls `GetMemoryMap`/`ExitBootServices`, asserts on a HOB list, and locates `EFI_RAMPARTITION_PROTOCOL`; `xbl_b` embeds the `0x9fc00000` DXE core. The runtime DXE allocations, the SMEM RAM partition table's final effect, and the actual descriptor list are still uncaptured. A root ADB check found `/sys/kernel/debug/smem/mem`, but it returns `SMEM_HEAP_INFO is NULL`; the `logfs` partition is an empty FAT12 volume, `logdump` is zero-filled, and `smem_log` carries modem QCSI/QCCI traffic. The combined map/HOB probe compiles in a disposable UniXNU copy against Mu_Basecore `release/202608`. Amber's tracked board is host-only, lacks firmware and boot-image configuration, and the upstream Mu-Silicium status list has no Amber/SDM630 entry. No runtime map or HOB list has been captured. | Build and inspect a device-specific UEFI firmware volume, UniXNU configuration, payload and Android boot image; then use a supported non-persistent launch to capture `GetMemoryMap()` and HOB descriptors before `ExitBootServices()`. |
| XNU CPU startup | Make-built and pipeline SDM630 kernels use eight CPU slots and an Affinity1 reset path. Android reports all eight CPUs online across two four-core Affinity1 groups; PSCI 1.0 uses SMC, and Linux brings up all eight. The live FDT has two `l2-cache` nodes, one per group. The host probe now models two AFF1 clusters without `HAS_CLUSTER`, which also gives the exception-entry `cluster_offsets` table a correct AFF1 index; runtime scheduler and processor-set behavior is unverified. `__start` and the ArmCpu secondary-start code are present in the image. UEFI handoff state, CPUECTLR_EL1.SMPEN state, EL1 write permission, and actual XNU startup are unverified. | Confirm the two-cluster parser and processor-set creation on the phone; confirm EL3 SMPEN setup or EL1 access grant and safe per-core write; verify PSCI CPU_ON and secondary startup before using additional cores. |
| Early XNU GIC and timer setup | The Make-built image contains the SDM630 GICv3 path, `ArmCpu`, `ArmDTPlatform`, and `arm64_platform_sleep_hook`. ADT structural prerequisites for the generic platform expert are provided by the existing converter. The legacy `pe_arm_map_interrupt_controller()` path still expects a `master` controller and MMIO timer; its failure return is ignored, but legacy timebase registration is skipped. | Determine whether the generic timer and ArmCpu path fully replace legacy `ml_init_timebase()` setup; confirm runtime platform configuration, GIC Group 0/Group 1 ownership, and PPI delivery before a device boot. |
| Reproducible XNU host link | Both paths now complete. The Make path built SDM630 with ArmCpu, ArmDTPlatform, source corecrypto, and the local kernel SDK `libfirehose_kernel`; the regular `unixnu build kernel` path selects `machine_config = "SDM630"` from the committed `pipeline/device` probe, applies all 64 patches (including the two-cluster draft), builds the archive set, links the kernel, and runs the profile prelink. Both output identities are recorded below. | Retain the Make-built kernel as the reference and use the pipeline outputs; the remaining link work is an Amber board profile and a donor-free component set, not the build mechanism. |
| Exact running kernel source revision | Binary identity is verified against the matching OTA: 4.4.206, `-Amber@aosp+`, 2020-07-23 build time, and Amber/SDM630 config. The closest identified public board-specific snapshot is `a054ec2`, a public 4.4.205 successor to the `DevelopedInside` mirror tip `612b7ce2`; its Amber defconfig remains `-lineageos`. The canonical LineageOS branch ref is older. The published [Yandex kernel source snapshot](https://github.com/yandex/YNDX000SB_kernel/commit/5af9ab2df5b6bad38e174501671d339e93f50232) dates to 2019-01-17 and its [Makefile](https://github.com/yandex/YNDX000SB_kernel/blob/5af9ab2df5b6bad38e174501671d339e93f50232/msm-4.4/Makefile) declares 4.4.78, so it is much older than the installed kernel. Exact source commit remains unknown. | Locate a verifiable source archive or build manifest for this exact package; use `a054ec2` as the nearest public board snapshot, not as the exact 4.4.206 source. |
| SDM630 shared SoC layer | No public upstream SDM630 layer was found: checked EDK2 source has SDM660 but no SDM630 package, and only individually matching GIC, timer, and SDHCI facts support limited reuse. A 2026-12-07 recheck of [`edk2-porting/edk2-msm`](https://github.com/edk2-porting/edk2-msm/tree/master/Silicon/Qualcomm) master still lists `sdm660`, `sdm670`, `sdm845`, `sm6225`, `sm6375`, `sm7125`, `sm7150`, `sm7325`, `sm8150`, `sm8250`, `sm8350`, `sm8475` and `sm8550`, but no `sdm630` directory. The repo-local `pipeline/soc` feed is a provisional probe, not a reviewed shared layer. | Publish the probe as a pinned SDM630 repository, or establish a compatible upstream package before selecting reusable code; keep hardware operations sourced and unverified until device evidence exists. |
| Amber board configuration and image | Not started; the configured UEFI map, MMIO register map, UEFI FD base/size (`0x9fc00000`/`0x300000`), and boot-image offsets are sourced, but runtime DXE allocations, the SMEM RAM partition table, and the exact required boot-image settings are not verified. | Fill sourced fields from `uefiplat.cfg` and the stock boot header, mark the runtime-only values unverified, then host-build and inspect the image before any device boot experiment. |
| UniXNU boot stages on Amber | Not tested. No Amber image has been booted. | Prepare a reviewed, non-persistent boot plan after a valid board image exists; record stage logs before updating tracker statuses. |

## Kernel-port start gate

The first kernel-porting work is the UniXNU XNU kernel and its platform layer;
this project is not replacing Android's Linux kernel. The upstream workflow
separates the shared SoC repository (CPU topology, controller resources,
platform operations and SoC patches) from the Amber board repository (enabled
CPUs, memory, reservations, peripheral wiring, firmware and packaging).
Amber's shared GIC and timer values are promising inputs, but they do not yet
provide the memory handoff or the SDM630 platform operations needed for an
honest board kernel config.

Host-side kernel work has started as an isolated build probe using UniXNU
`137740473de6ce9026484f69eb3c5d1703cf77ee`, the candidate iPadOS
`17.7.11-21H461` / XNU `10063.141.1` profile, and a temporary local SDM630
profile stub. The profile resolved and XNU compiled through its bootstrap
pass. Its first full link stopped at the unresolved
`_arm64_platform_sleep_hook` referenced by `ArmCpu`. A follow-up build added a
temporary null-initialized definition in a scratch archive and linked a native
ARM64 Mach-O at
`../UniXNU/out/amber-probe/ipados-17.7.11-21H461/amber_probe/kernel/kernel.macho`
(SHA-256 `549d811fea0489d8aad3e68f81dd7dd3d2e9d43b676977744dc76984fe9bf30e`).
It used UniXNU's inherited `BCM2837` XNU machine build target and skipped
prelink. The artifact is a host build candidate only: the scratch hook is not
an Amber implementation, and the probe did not use an Amber device tree,
firmware, or userland identity.

The temporary build also exposed a patch-series dependency: the generic
`zzz-boot-progress.patch` expects the guarded insertion from
`sheng-platform-power.patch`. The probe applied that optional patch with its
feature disabled to continue compilation. This is build-pipeline evidence
only; it does not justify enabling Sheng power code on Amber. The first proper
implementation milestone is a sourced SDM630 platform layer that resolves the
ArmCpu platform hook, uses the observed PSCI/GIC/CPU inputs, and has an explicit
sleep-disabled policy until a board wake path is implemented. In parallel,
the ADT needs the actual board identity and a verified reservation policy.

The pre-handoff UEFI map remains the main device-side requirement for safely
building a bootable payload. The exact Android Linux source commit is useful
for provenance, but does not determine the selected XNU ABI. After a successful
host kernel and ADT build, prepare a reviewed temporary-boot plan for when the
phone is available.

## XNU CPU startup host probe

The scratch iPadOS 17.7.11 build now links a native-only ARM64 Mach-O after
applying the Amber-specific draft
[`amber-smp.patch`](../drafts/amber-smp.patch) from its temporary SoC series.
The build tree has `MAX_CPUS = 8` in its inherited BCM2837 machine block, and
its reset vector matches a secondary CPU using Affinity0 plus Affinity1. The
artifact is 19,075,064 bytes with SHA-256
`ada4f7b553fa91db1213a6902a7c061c980fbd94213b694d478c339cdc3e9293`.
UniXNU reports `MH_EXECUTE`, `native-only`, `prelink_skipped: true`, and
`boot_verified: false`. The temporary build also still needs a scratch null
definition of `arm64_platform_sleep_hook` to link.

The XNU source's `ml_get_cpu_number()` masks and compares MPIDR Affinity0 and
Affinity1. The live Amber IDs (`0x0–0x3`, `0x100–0x103`) fit that lookup. A
read-only Android runtime check reports eight online CPUs. Linux logical CPUs
0–3 map to MPIDRs `0x100–0x103` and its `physical_package_id=1`; logical CPUs
4–7 map to MPIDRs `0x0–0x3` and `physical_package_id=0`. Both groups expose
core IDs 0–3 and singleton thread-sibling lists. The live FDT marks all eight
nodes `arm,armv8`, so available evidence points to two four-core physical
Affinity1 groups with one CPU implementation type. The pstore early console
reports `Booting Linux on physical CPU 0x100`, so the firmware enters the
kernel on an Affinity1=1 core; that is the case the two-cluster
`cluster_offsets` sizing must handle.

In this XNU build, `HAS_CLUSTER` is not enabled. The reset-vector patch must
still retain Affinity1 to find each CPU's boot data. XNU's generic topology
parser otherwise groups by CPU cluster type, not physical Affinity1; with all
cores `CLUSTER_TYPE_SMP`, `MAX_CPU_CLUSTERS=1` produces one logical scheduler
cluster. Enabling `HAS_CLUSTER` solely to expose the two physical groups is not
safe: pinned XNU also gates Apple-specific IPI targeting, cluster power and CPU
override paths on that macro. The probe now takes the narrower route described
under [Normal UniXNU pipeline with SDM630 selection](#normal-unixnu-pipeline-with-sdm630-selection):
`MAX_CPU_CLUSTERS=2` and MPIDR Affinity1 for the parser's cluster id, without
defining `HAS_CLUSTER`. That models two logical clusters and makes
`ml_cpu_cache_sharing(2, …)` report four CPUs instead of eight. Whether this
matches Qualcomm's interconnect, cache and power topology is still unverified
on the phone.

Android's live FDT identifies PSCI 1.0 via SMC. Its kernel log says PSCIv1.0
was detected, standard PSCI v0.2 function IDs are used, and eight processors
were activated. This verifies Android's CPU bring-up only; it does not verify
XNU or the UEFI handoff path. The Linux PMU driver reports seven counters
available. The [Cortex-A53 TRM](https://documentation-service.arm.com/static/6040c321ee937942ba301626)
specifies six event counters plus a cycle counter, consistent with that log.
The scratch XNU machine config therefore sizes `CORE_NCTRS` to seven, but this
candidate build disables `CONFIG_CPU_COUNTERS`; no XNU PMU access is validated
or enabled.

The same TRM says `CPUECTLR_EL1.SMPEN` resets to zero and must be set before
enabling the data cache for coherent access between cores. It also says
Non-secure EL1 can write CPUECTLR_EL1 only when the ACTLR_EL2 permission bit
and ACTLR_EL3[1] allow it; the latter is controlled by EL3 firmware. Android's
successful eight-core operation shows some stage establishes coherency, but
does not identify whether that is Qualcomm firmware, Linux, or both. The
pinned XNU source and closest public Yandex Linux source do not contain a
matching SMPEN setup reference in the inspected startup paths. The actual
register state and EL1 write permission at UEFI handoff are unknown. Therefore
the port must establish that EL3 sets SMPEN on every core before cache enable,
or establish both the access permissions and a safe per-core XNU write. These
observations improve the startup requirements, but are not proof that PSCI
`CPU_ON`, GIC redistributors, or XNU start-up work on Amber.

Pinned XNU `start.s` sends the cold primary path through `start_first_cpu` and
the secondary reset path through `start_cpu`; both join `common_start`. That
shared path writes `SCTLR_EL1_DEFAULT`, whose definition enables both `M`
(MMU) and `C` (data cache). The location immediately before that write is a
common per-CPU place to establish SMPEN after firmware permissions are known.
The SDM630 machine draft now carries an opt-in `SDM630_SMPEN_BY_KERNEL` block
there: it reads CPUECTLR_EL1, sets bit 6 while preserving other bits, writes
it back, and executes `isb`. The macro is not defined by default. A host
assembly compile with the macro enabled emitted the expected `mrs`/`orr`/`msr`
sequence, but the linked kernel does not contain it, and no register access or
device startup was tested. Do not enable the block until the EL3 access grant
is established; a denied access would trap during early boot.

The closest public board-specific [Yandex Linux source snapshot](https://github.com/LineageOS/android_kernel_yandex_sdm660/tree/a054ec2ac9b403ea9ae0bd3501471726c640d749)
uses generic `__cpu_setup` for primary and secondary processors. A search of
its reachable `head.S`, `proc.S`, and `smp.c` paths found no SMPEN register
write. This is a negative search in a public 4.4.205 reference, not proof
about the installed 4.4.206 kernel or Qualcomm firmware.

The prototype patch was originally scoped by a temporary Amber SoC series and
used the inherited BCM2837 machine block and `BCM2837` assembly define as a
build carrier. That carrier stage is superseded: the committed
`drafts/amber-sdm630-machine.patch` adds a real `SDM630` machine configuration,
and the repo-local `pipeline/device` and `pipeline/soc` feeds select it
end-to-end. The host build links without a null shim because the machine patch
provides `arm64_platform_sleep_hook`. The remaining work is not build
selection but device evidence: PSCI `CPU_ON`, GIC redistributors and per-core
entry on the phone.

The host build record originally showed XNU assembly receiving
`ARM64_BOARD_CONFIG_BCM2837` from `MACHINE_CONFIGS`; the generated
`BCM2837.h` then defined the carrier macro used by `start.s`, and the pinned
`scripts/build-xnu-4k-baseline.sh` hardcoded that machine for headers, object
directories and output names. The machine-selection and object-path drafts
replace that path: `board.toml` sets `machine_config = "SDM630"`, the
compile-record and archive helpers resolve `DEVELOPMENT_ARM64_SDM630`, and the
normal pipeline links `mach.development.sdm630.unstripped.noctf`. SoC topology,
DTSI and hardware operations still belong in the SDM630 layer; that layer is
now version-controlled under `pipeline/soc` but remains a local, unpublished
probe rather than a standalone pinned shared repository.

## Experimental SDM630 machine target

[`drafts/amber-sdm630-machine.patch`](../drafts/amber-sdm630-machine.patch)
extends the previous CPU-start draft with an XNU `SDM630` machine target and
the optional, disabled SMPEN initialization block. The two patches were
applied in order to a fresh copy of the pinned XNU source. In an
isolated copy of the already patched XNU tree, the target was added to
`MakeInc.def`, paired with a temporary machine `MASTER`, given a separately
exported board header, and assigned an SDM630 Affinity1 reset-vector branch.
`installhdrs` and the full `build` target completed with
`MACHINE_CONFIGS=SDM630`. The native output is an 18,803,032-byte arm64
Mach-O (SHA-256
`d6093ec65fe498507582680df265404749ad417bc0985cb46f98c13acf6e8a2a`). Its
`start.o` record carries `ARM64_BOARD_CONFIG_SDM630`, and disassembly confirms
the reset-vector MPIDR mask is `0xffff`.

This is build-system feasibility evidence, not a board kernel. The temporary
`MASTER` copies the BCM2837 kernel feature set; `NO_MONITOR`, processor header
defines, and XNU's topology model for two homogeneous physical clusters need
review against pinned XNU and Qualcomm/Arm sources. `CORE_NCTRS=7` is a
compile-time size consistent with the Cortex-A53 counter inventory, but the
candidate config sets `CONFIG_CPU_COUNTERS=0`, so no PMU implementation is
claimed. No PSCI, GIC, interrupt, timer, memory, platform-power or UEFI
handoff implementation is included. The artifact has not been prelinked or
booted. The draft patch applies after
[`amber-smp.patch`](../drafts/amber-smp.patch) to the current pinned source
patch baseline, but the normal UniXNU driver could not select it at that
revision: the pinned build script and profile still hardcoded the BCM2837
target and output paths.

Inspection of the pinned UniXNU checkout narrows that integration work. In
`scripts/build-xnu-4k-baseline.sh`, `MACHINE_CONFIGS=BCM2837` is fixed in both
the header and kernel builds. `DEVELOPMENT_ARM64_BCM2837` is also embedded in
the compile-record gate, object-directory cleanup and mode stamps, while the
linked output is named `mach.development.bcm2837.unstripped`. The Python driver
`scripts/unixnu/kernel.py` separately looks for the BCM2837 `startup.o.json`
record, and the iPadOS 17 profile's prelink input names the BCM2837 kernel
artifact. Therefore adding `SDM630` to XNU's own `MACHINE_CONFIGS` list is not
enough: the selected machine must flow from an OS/board profile into both
build passes, all cache and compile-record paths, and the profile's kernel
input path. The current profiles contain no machine selector. Keep
BCM2837 as the default for existing devices while adding the Amber selection;
do not rename or overwrite its current outputs.

[`drafts/unixnu-machine-config-selection.patch`](../drafts/unixnu-machine-config-selection.patch)
is a proposal against UniXNU source revision
`137740473de6ce9026484f69eb3c5d1703cf77ee`. It adds a validated
`[kernel] machine_config` input (defaulting to `BCM2837`), carries it through
the XNU driver's environment, derives the compile-record and object paths,
and parameterizes all four OS-profile kernel paths. The two XNU build passes,
header cache marker, and machine-specific header object directories follow the
same selection. The patch applies to a clean copy of that UniXNU revision;
`bash -n` and Python syntax parsing pass. It was later applied in a disposable
worktree together with the component-record and object-path drafts, and a probe
board selected `machine_config = "SDM630"`. That run applied all 63 XNU
patches, built the archive set, linked the machine-target kernel, and ran the
profile prelink; the commands and hashes are in
[Normal UniXNU pipeline with SDM630 selection](#normal-unixnu-pipeline-with-sdm630-selection).
The change is still a draft against the pinned revision rather than an adopted
upstream change, so an unpatched checkout remains BCM2837-only.

The current connected-device checks were read-only. They confirmed the live
FDT PSCI SMC interface, two Linux four-core groups, eight online CPUs, the
kernel's seven-counter PMU report, and an identical live-FDT hash across
sessions. A 2026-12-06 session also captured the previous boot's pstore console
and the memblock/CMA layout. None of these checks entered fastboot or
recovery, booted an image, wrote partitions, or captured a pre-OS firmware
memory map.

## Minimal Amber ADT-input prototype

[`drafts/amber-platform-minimal.dts`](../drafts/amber-platform-minimal.dts)
contains only values directly confirmed by the saved live FDT: eight MPIDRs,
the 19.2 MHz timebase, PSCI SMC, the GICv3 register windows and the physical
DRAM span. Its two live memory tuples are adjacent:
`0x80000000/0x80000000` ends exactly at `0x100000000`, where the next tuple
`0x100000000/0x7e4c0000` begins. The draft coalesces them into
`0x80000000/0xfe4c0000` because the current ADT generator requires one
contiguous range. This describes the physical span; it does not mark the entire
span as firmware-free or kernel-usable memory.

The draft DTS compiled with `dtc`, and the checked UniXNU converter emitted a
12,196-byte ADT containing `chosen`, eight CPUs, PSCI `smc`, `arm-io/intc`,
`defaults`, `options` and `product`. The output is a structural host artifact,
not an Amber boot result. The prototype omits the Apple product identity,
peripheral inventory, reserved-memory map, firmware-owned ranges and runtime
UEFI/HOB inputs; generated binary files remain outside Git.

## DarwinBoot to XNU entry ABI

Source inspection of the pinned UniXNU DarwinBoot loader and pinned XNU
`b7545ced` confirms the loader's `DARWIN_BOOT_ARGS` offsets match the Darwin 23
`boot_args` layout: `Video` is at `0x28`, the device-tree pointer at `0x60`,
the command line at `0x6c`, `memSizeActual` at `0x478`, and the structure is
`0x480` bytes. The loader sets the XNU virtual and physical bases, memory
window, used-image end, device tree and display fields before transferring
control. Its final ARM64 shim runs at EL1, drops the data/instruction caches
and MMU, invalidates translations, then branches to the physical Mach-O entry.
Pinned XNU's `_start` trampoline branches to `start_first_cpu`, which reads
the boot-argument pointer from `x0` and uses the virtual base, physical base,
memory size, and boot flags immediately. This verifies a source-level ABI
match and makes the existing loader a plausible handoff mechanism for the
SDM630 prototype.

The UniXNU DT converter also builds the `/arm-io/ranges` mapping expected by
XNU: it selects a non-zero base by aligning the lowest exported hardware
register down to 16 MiB, stores the base and window size in `ranges`, and
rewrites each exported register as an offset from that base. XNU's
`pe_arm_get_soc_base_phys()` reads the base back and adds it to the GIC
register offsets before mapping them. This is consistent with the Amber GIC
values in the prototype DTS and avoids double-counting the physical base.

DarwinBoot defaults to a 256 MiB physical window unless the ADT's
`/chosen/darwinboot-memory-size` property requests a different size. Without
an excluded-range table, it allocates the entire window from one contiguous
UEFI conventional-memory run; it does not automatically add the rest of
Amber's DRAM span to XNU's managed memory. This gives a bounded first-handoff
option, but neither a suitable Amber run nor enough memory for a usable iOS
system has been established. Choose the board's window only after inspecting
the firmware map and validating XNU's memory requirements.

This does not validate the contents of the Amber arguments or establish that
the complete UEFI firmware payload can run on Amber. In particular, usable RAM
must be derived from the accepted firmware memory map, not the coalesced FDT
span, and the platform's early GIC, timer, CPU and pmap initialization still
needs implementation and device evidence. No loader handoff or XNU boot has
been attempted on the handset.

## DarwinBoot allocation window and the iOS 17 memory ABI

The repository pipeline's donor-prelinked candidate is 51,937,280 bytes on
disk, while its non-empty Mach-O segment span is 65.05 MiB
(`0xfffffff00427c000`–`0xfffffff00838a000`). DarwinBoot's XNU memory window is
256 MiB by default, and its parser accepts configured windows only from 256 MiB
to 8 GiB in 2 MiB steps. Without an excluded-range table, `AllocateWindow()`
must reserve that entire window from one contiguous `EfiConventionalMemory`
run; it does not fall back to a smaller window.

The pinned Amber XBL `uefiplat.cfg` explicitly labels a 148 MiB region
(`0x94000000`–`0x9d400000`) as `Conv`. This alone is smaller than DarwinBoot's
minimum/default 256 MiB allocation. The matching public Qualcomm source reads
the SMEM RAM partition table and adds its system-memory SDRAM ranges as
conventional, so the static 148 MiB row is not the full map. The actual table,
UEFI reclassification, and runtime map have not been captured; therefore a
256 MiB contiguous allocation still cannot be claimed. The candidate's
65.05 MiB segment span plus DarwinBoot's minimum 32 MiB table reserve needs
at least about 97 MiB of contiguous head memory before the ADT and optional ramdisk are added; that
is only the loaded head, not the current whole-window allocation requirement.

DarwinBoot can instead allocate a head and span holes when the ADT includes
`/chosen/darwinboot-memory-excluded`. The pinned iPadOS 17.7.11 profile does
not include XNU support for that property; the available support patch is under
the much newer macOS 27 profile and targets XNU 12377, not 10063.141.1. A
host-side dry run against the probe's already-patched XNU 10063 tree shows that
this is not a clean cherry-pick. The `arm_vm_physmap_slide()` hunk does not
apply, so the aperture would still map the excluded bytes. The newer page-array
startup hunks also target a different `pmap_startup()` layout and do not apply;
in particular, the page enumeration/release path would still treat excluded
entries as ordinary pages. The loader property alone therefore does not make
these gaps safe for XNU's page allocator.

There is a second required compatibility change: DarwinBoot sets
`boot_args.memSizeActual` to usable bytes (`window - excluded`), while XNU
10063's `ml_get_booter_memory_size()` subtracts that value from the full
`memSize`. The macOS 27 profile has a separate fix for the resulting unsigned
underflow in the boot-stolen memory statistic; an Amber backport must include
or independently resolve this accounting case too. The ADT table uses
unaligned 64-bit `(base, size)` pairs written by DarwinBoot's unaligned helpers;
the XNU reader must preserve that exact representation.

A first supported boot therefore needs either runtime evidence of one 256 MiB
conventional run, or a separately reviewed and build-qualified backport of the
excluded-range ABI and its accounting fix to XNU 10063.141.1, followed by
corresponding profile selection. Neither path is qualified yet.

A port-specific draft is now in
[`drafts/amber-xnu10063-window-memory.patch`](../drafts/amber-xnu10063-window-memory.patch).
It applies cleanly to the generated iOS 17.7.11 SDM630 probe source after that
tree's existing patches. Using each object's compile command recorded by the
successful probe build, all five changed C translation units compile with zero
errors; `nm` also shows the new excluded-range and boot-memory accounting
symbols are present and referenced across the expected objects. This is
compile-only evidence: the draft is not in the profile patch series, has not
been linked into a kernel, and has not run on hardware. A separate broad Make
invocation using guessed profile flags failed in unrelated XNU files and could
not replace the profile build as a whole-kernel check.

A source-level ABI check against the sibling UniXNU DarwinBoot checkout now
confirms the placement contract the draft relies on. When the exclusion table
is enabled, DarwinBoot sets `boot_args.topOfKernelData` to `Address + Used`,
after the kernel, boot arguments, ADT, and staged payload, and allocates a
head of `Used + DARWIN_WINDOW_RESERVE(WindowSize)`. That reserve macro matches
the draft's `max(window / 64, 32 MiB)`. DarwinBoot writes the table as ascending
unaligned native-endian 64-bit `(base, size)` pairs; XNU copies it into boot
memory before the VM page allocator consumes the map. This removes the
source-level concern that the table copy overlaps the loaded ADT or ramdisk.
It does not qualify the XNU patch, select the option in Amber's profile, or
establish that a suitable span exists in Amber's runtime firmware map.

## SDM630 target kernel host link

The scratch SDM630 XNU target now produces a linked ARM64 Mach-O executable.
It uses the candidate iPadOS `17.7.11-21H461` / XNU `10063.141.1` profile,
`MACHINE_CONFIGS=SDM630`, the DEVELOPMENT kernel config, and the Amber draft
CPU/GIC patches. The output is 17,870,416 bytes with SHA-256
`63c6c4738cbda5a51ac702230d305841cdbb5aa9916070cb272b78a7b23991bb`.
`file` identifies it as an arm64 Mach-O executable; `otool` reports
`MH_EXECUTE` and an iOS minimum version of 17.0, and `nm` locates XNU's
`__start` entry at `0xfffffff007b4b488`.

The first normal Make link reached LTO and then failed because the installed
Xcode SDK had no `libfirehose_kernel`. The matching archive was already built
in UniXNU's local iOS profile SDK. The scratch final link was completed
explicitly with Xcode's `justlto.o` output and that archive. This proves the
target can be linked on the host; the repeatable Make invocation still needs
to pass the local archive search path without replacing the iPhoneOS SDK used
for compilation and the sysroot.

This executable is not a bootable Amber image. It has not been prelinked or
wrapped in a DarwinBoot/BootShim payload, and it was not run on the handset.
Its successful link does not validate XNU's early memory, pmap, PSCI, GIC,
timer, or secondary-CPU behavior. The remaining platform implementation,
Amber ADT, accepted UEFI memory map, and device-side bring-up are still
required before a temporary boot attempt can be assessed.

## ArmCpu timer adapter compile

The Amber `ArmCpu` timer draft was applied in a disposable UniXNU worktree at
the pinned component revision. The machine-selection patch and the separate
component-record patch now apply together; the latter adds `-fno-lto` for
`ArmCpu`, because the XNU compile record enables full LTO and the component
audit expects a regular Mach-O object. With
`UNIXNU_XNU_MACHINE_CONFIG=SDM630`, the normal `build-arm-driver.py ArmCpu`
step compiled against the `DEVELOPMENT_ARM64_SDM630` record, emitted
`libArmCpu.a`, and passed the arm64/iOS Mach-O object audit. The archive
SHA-256 is
`2e99af391c4c1480dd4766811bbf2d450fbf3c37654a7e463f133c86d8bb4335`.
This verifies the normal component-builder path and target ABI selection, but
not the final XNU Make link or the INTID 19 interrupt path at runtime.

## ArmDTPlatform host build and ADT inputs

In the same disposable UniXNU worktree, `build-arm-driver.py ArmDTPlatform`
initially emitted an LLVM bitcode object because the XNU compile record uses
full LTO, which failed the component script's arm64 Mach-O audit. The
component-record draft now disables LTO for both `ArmCpu` and `ArmDTPlatform`.
The repeated normal build produced a Mach-O archive and passed the arm64/iOS
object audit; `libArmDTPlatform.a` SHA-256:
`84e3f735920035b86ea04279cb31cf11790e9f6b5624f9af80f45e5614d3d305`.

`ArmDTPlatform::configure()` requires `/cpus`, `/arm-io`, `/defaults`, and
`/options`, plus `/chosen`'s `nvram-bank-size` and non-empty
`nvram-proxy-data`. UniXNU's ADT converter creates `/defaults` and `/options`
and supplies an 8 KiB volatile CHRP NVRAM proxy in `/chosen`; the Amber DTS
provides the CPU/PSCI and GIC inputs from which `/cpus` and `/arm-io` are
formed. This establishes that the structural checks can be met by the current
builder without copying phone NVRAM. It does not show the platform expert
configures successfully on the device or that all required peripherals are
present.

The XNU baseline also has a legacy `pe_arm_map_interrupt_controller()` path
that searches for `interrupt-controller = "master"` and an MMIO timer `reg`.
Amber describes a GICv3 interrupt-controller flag and a system-register timer
PPI, not a memory-mapped timer. `pe_arm_init_interrupts()` returns early when
those old nodes are absent, and its caller in `pe_init.c` ignores the return;
the normal ArmCpu path enables the virtual timer PPI separately. Whether
skipping this legacy registration leaves any required clock setup missing
remains an explicit pre-boot question.

## SDM630 XNU Make build with ArmCpu

In a disposable UniXNU worktree, the machine-selection and component-record
drafts were applied. Its scratch XNU source already contained the pinned
UniXNU patch set and Amber's `amber-smp.patch` and
`amber-sdm630-machine.patch`. The patched `build-xnu-4k-baseline.sh` then ran
the actual XNU Make build with `XNU_ARMCPU=1`, `XNU_ARM_DT_PLATFORM=1`, and
`XNU_SOURCE_CORECRYPTO14=1`, using the full Xcode toolchain and local kernel
SDK archive. `UNIXNU_PATCH_LIST` was set to mark that scratch source as already
patched, so the script skipped reapplying the series. The command exited 0.

The resulting `mach.development.sdm630.unstripped` is a 19,186,544-byte
arm64 Mach-O `MH_EXECUTE`, with iOS 17.0 `LC_BUILD_VERSION` and `__start` at
`0xfffffff0073f8488`. `nm` finds the `ArmCpu` and `ArmDTPlatform` classes and
`_arm64_platform_sleep_hook` at `0xfffffff007ae7238`, proving the real XNU
definition was linked. The first linked version had SHA-256
`4e2823e2bfdaaa479e686ecb471b71d3e8203a02c8ad36d66d89ce7d09b06628`; after
correcting the Group 0 mask for Amber INTID 19, the rebuilt image has SHA-256
`1a4ea65b5fdd98380d3262fd472404d30be9278c3c1061747fc00797b6a250dd`.
`pe_fiq.o` disassembly in that build contains the corrected `0x81f7ffff` mask
and INTID 19 enable. The ArmCpu component selects INTID 19 in its normal timer
handler path. The Make build completed with exit 0.

This is a host-linked kernel with static GIC/timer adaptations. It is not a
prelinked driver collection or a boot image. The full UniXNU CLI, Amber board
profile, prelink, ADT handoff, and handset boot remain unverified.

## Earlier manual SDM630 link with ArmCpu

A separate scratch final link force-loaded that `libArmCpu.a` alongside the
profile's `libfirehose_kernel` and a temporary archive containing the null
`arm64_platform_sleep_hook` variable. The latter is a link-only stand-in for
the SDM630 definition now drafted in `osfmk/arm/arm_init.c`; that patched XNU
source also compiled against the target record and exported the expected
symbol. The resulting 17,818,200-byte ARM64 Mach-O has `MH_EXECUTE`, an iOS
17.0 load command, XNU `__start` at `0xfffffff007235488`, and visible ArmCpu
symbols. Its SHA-256 is
`b9746f576692a2785290ae383439892af5bea8bdfc520dfa3c2c0e803a1e33ce`.

That earlier manual link verifies static inclusion only. It used a separate
null-hook archive and was superseded by the Make-built kernel above, which
contains the compiled XNU hook definition. Neither link proves that an IOKit
personality is prelinked, that the driver starts or handles timer PPIs, or
that Amber boots. The executable has not been run on the handset.

## iPadOS donor kernelcache prelink candidate

The pinned `ipados-17.7.11-21H461` profile names one donor kernelcache, and
its required hash is now satisfied locally. The profile's restore image was
read with HTTP range requests: only the ZIP directory and the 16,238,580-byte
`kernelcache.release.ipad7` entry were fetched, and the entry is an Apple IM4P
container. Stripping the IM4P wrapper left a 16,238,508-byte LZFSE payload;
decompressing it produced a 46,415,872-byte arm64 kernelcache whose SHA-256 is
`f18b4df865405f2a287b84977d7aca745e056d656d9fc9df1662970ce2969de7`, matching
the profile `kernelcache_sha256`. The donor bytes remain outside Git.

`kits/XnuPrelink/emit_prelink.py` was then run against the SDM630 Make-built
native kernel (`1a4ea65b…a250dd`, 19,186,544 bytes) with the profile's exact
`slide = -0x1000000`, all 31 `roots`, and
`early_security_init = com.apple.driver.AppleMobileFileIntegrity=0xfffffff005ab4ae0`.
The native kernel carries both required ABI markers,
`_kalloc_sparse_prelink_index_version` and
`_native_prelink_security_init_version`, so the run succeeded and emitted a
52,031,488-byte `MH_EXECUTE` arm64 candidate with SHA-256
`43e51ab9a510ee81b56b8c3edf9e3661174f9446b50b87d85fa42776bb1002d6`.

The candidate retains the SDM630 kernel's `__start` at `0xfffffff0073f8488`,
`ArmCpu`, `ArmDTPlatform`, and `_arm64_platform_sleep_hook`. It contains 30
executable components plus one codeless personality bundle
(`com.apple.iokit.IOHIDEventDriver`), all 7 kernel interfaces, 69,294 pointer
bindings (42,532 to native kernel exports and 26,762 within components), and
260,779 preserved PC-relative encodings. The emitted coalesced ranges are
`__PRELINK_TEXT` `0xfffffff00427c000/0x6a4000`, `__PLK_TEXT_EXEC`
`0xfffffff004920000/0x1380000`, `__PLK_DATA_CONST`
`0xfffffff005ca0000/0x364000`, `__PRELINK_DATA`
`0xfffffff006adc000/0x154000`, and `__PRELINK_INFO`
`0xfffffff00832c000/0x76000`; the sparse index has 30 headers. The AMFI
initializer was slid to `0xfffffff004ab4ae0`.

An independent check of the report and image found every binding site inside
a selected component extent, every binding target inside either a component
extent or a native kernel segment, every component extent inside its
coalesced range, and no overlapping extents or module entry points. This
validates address binding and image assembly for this XNU revision and donor
pairing. It does not validate execution.

The tool deliberately reports `loadable = false`, `abi_qualified = false`,
`instruction_relocation_complete = false`, and `runtime_qualified = false`,
and leaves every component instruction byte unchanged; only the cache's
listed pointer sites are rebound. It is an experimental candidate, not a
qualified kernel. The 30 components are iPad7,1 board and platform drivers
(`AppleARMPlatform`, `AppleARMWatchdogTimer`, `ApplePMGR`, `IODARTFamily`,
`AppleM2ScalerCSCDriver`, `IOGPUFamily`, `apfs`, and others) whose device-tree
and MMIO expectations are the donor's, not Amber's. The native kernel also
still lacks an SDM630 SoC layer, and this run was invoked directly rather than
through `unixnu build` or the machine-selection profile path; the later
normal-pipeline run with the same profile parameters is recorded below. The
candidate was not wrapped in a BootShim/DarwinBoot payload, written to a boot
image, or run on the handset.

## Normal UniXNU pipeline with SDM630 selection

A disposable UniXNU worktree (`/private/tmp/amber-unixnu-patchcheck`) carrying
`drafts/unixnu-machine-config-selection.patch`,
`drafts/unixnu-machine-component-record.patch`, and the new
`drafts/unixnu-machine-object-paths.patch` was driven through `unixnu build
kernel` under Python 3.12 against a probe device at
`/private/tmp/amber-sdm630-pipeline`. The probe board selects
`machine_config = "SDM630"`, keeps the existing `amber_probe_defconfig`, and
adds a device patch series with `amber-sdm630-machine.patch` and
`amber-xnu-gic-v3.patch`; the local SoC feed supplies `amber-smp.patch` and
`sheng-platform-power.patch`. The driver resolved 63 patches from the arch,
SoC, OS, and device series and applied all of them to XNU `d8b8029…`. The
prepared source contains `ARM64_BOARD_CONFIG_SDM630`, `MAX_CPUS 8`, and the
`/arm-io/intc` fallback.

Two host prerequisites were required and are environmental, not kernel
changes. `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer` is needed
because the default `xcode-select` points at CommandLineTools, which lacks
`migcom` and `iig`. The driver and archive builders must also run on Python
3.11 or newer; the system `python3` (3.9) has no `tomllib`.

The new object-path draft adds `scripts/xnu_objects.py` and makes
`build-arm-driver.py`, `xnu_symbols.py`, `build-mockfs-fixture.py`, and
`build-libpthread-kernel.py` resolve `DEVELOPMENT_ARM64_{machine}` from
`UNIXNU_XNU_MACHINE_CONFIG`. Before this change the corecrypto builder aborted
with "No XNU symbol names", because the machine-selected tree never writes the
hardcoded BCM2837 path.

The command exited 0. It built the archive set (corecrypto and namespaced
corecrypto, ArmCpu, ArmDTPlatform, SoftwareAES, AES bindings, mockfs, pthread),
linked `mach.development.sdm630.unstripped.noctf` (19,091,704 bytes, SHA-256
`9a92ee916a1852c07c1c5e0dad8f20c66adb1588acaa1525e8850d5fe20eaa7c`, `__start`
at `0xfffffff0073f0488`), and ran the profile prelink against the pinned
`f18b4d…2969de7` kernelcache. The result is a 51,937,280-byte arm64
`MH_EXECUTE` at
`out/amber-sdm630-pipeline/ipados-17.7.11-21H461/amber_probe/kernel/kernel.macho`
with SHA-256 `7b96d0e0a67365bd98d7b0b02dc61084229d16fd19e2240996f3ff09269eea5a`.
The output differs from the direct Make-build candidate because the pipeline
also links the SoftwareAES, mockfs, and pthread archives that the manual Make
invocation did not include.

The generated report names the pipeline kernel as `native_sha256`, so the
prelink consumed the machine-selected binary. It contains the same 30
executable components plus codeless `IOHIDEventDriver`, 7 kernel interfaces,
69,294 bindings (42,532 kernel, 26,762 component), and 260,779 preserved
PC-relative encodings as the direct run. An independent check confirmed all
119 extents lie inside the coalesced segments with no overlaps, every binding
site is inside a component extent, every binding target is inside a component
extent or a native segment, and every module entrypoint is inside an extent.
The AMFI early-security initializer is slid to `0xfffffff004ab4ae0`.

The native kernel header declares zero-size placeholders for `__PRELINK_TEXT`
(0xfffffff004004000), `__PRELINK_INFO`, `__PLK_TEXT_EXEC`, `__PRELINK_DATA`, and
`__PLK_DATA_CONST`. The candidate replaces them with the emitted ranges
(`__PRELINK_TEXT` 0xfffffff00427c000, `__PLK_TEXT_EXEC` 0xfffffff004920000,
`__PLK_DATA_CONST` 0xfffffff005ca0000, `__PRELINK_DATA` 0xfffffff006adc000,
`__PRELINK_INFO` 0xfffffff008314000), matching the earlier finding that the
runtime reads these ranges from its own Mach-O header. This is a static check
only.

A further static check confirms the pipeline kernel keeps the two safety
policy choices. `_arm64_platform_sleep_hook` at `0xfffffff007ab7238` contains
zero, so the null sleep policy survives the machine selection, and the
`SDM630_SMPEN_BY_KERNEL` block in `start.s` is not defined anywhere in the
build, so no cache-coherency register write is emitted. The `__start` word is
the expected XNU prologue. These are header and object checks; no context
register was read and no CPU was started.

The probe defconfig also listed `CONFIG_XNU_EXTRA_LD_ARCHIVES` pointing at a
scratch `libAmberBootDefaults.a` that defined the same null hook. A second
probe, `amber-sdm630-clean`, removed that line and built and prelinked
successfully. The resulting 19,085,952-byte kernel (SHA-256
`79ab45677da0b05f9c87bb74168e9ea483085f019dc7443c506cdf2fe3d92e7f`) still
contains `_arm64_platform_sleep_hook` at `0xfffffff007ab7238`, so the
`arm_init.c` definition from `amber-sdm630-machine.patch` is the actual
provider and the scratch archive was inert. Its prelink candidate is
51,929,088 bytes with SHA-256
`34ba58530ae85da473888733d1e7d85c30ce92011d1ca5e43671d6eff8075ae6`.

The two builds are not byte-identical even though the code and data segment
sizes and the 67,657 symbol names match: the kernel embeds the absolute build
tree path in `__FILE__` strings and a build timestamp in the version string, so
symbol addresses shift and `__LINKEDIT` changes size. The clean hash is a
separate build identity, not evidence of a source difference. Byte-for-byte
equality is therefore not a valid reproducibility test for this build as it
stands.

To make the run reproducible from this repository rather than `/private/tmp`,
`pipeline/device` now holds the probe board and `pipeline/soc` the provisional
SoC feed. The device board selects `machine_config = "SDM630"`, references the
canonical patches in `drafts/` by relative path, and reaches the SoC feed
through a relative local source in `feeds.toml`. The probe defconfig no longer
links the scratch hook archive. A build from those committed inputs with
`--out /private/tmp/amber-repo-out` resolved the same 63 patches and exited 0.
It linked a 19,074,432-byte kernel (SHA-256
`ea8a6637fa03f709cca0555b65c5e86f547541a14690dbff9114352bc1560249`) and
produced a 51,916,800-byte prelink candidate (SHA-256
`7d2f8cab0c47b20cf620c0a0f8093b61df8703f5eef986b5522305a56315f92c`) with the
same 30 components, 69,294 bindings, 7 kernel interfaces, 119 extents, and
260,779 preserved PC-relative encodings. The hash differs from the
`/private/tmp` run for the embedded-path reason above. The feed is still a
local, unpublished probe, not a standalone pinned shared SoC repository.

The probe now also carries
[`drafts/amber-sdm630-clusters.patch`](../drafts/amber-sdm630-clusters.patch).
The saved live FDT supplies the cache topology directly: eight `cpu@` nodes in
two four-core AFF1 groups (`0x0–0x3` and `0x100–0x103`), and exactly two
`l2-cache` nodes with `cache-level = <2>`, each referenced by one group through
`next-level-cache` (phandles `0x0f` and `0x05`). Without `HAS_CLUSTER`, the
pinned parser sets `phys_cluster_id = (cpu->cluster_type == CLUSTER_TYPE_P)`,
so every SMP CPU lands in cluster 0; with `MAX_CPU_CLUSTERS = 1`,
`ml_cpu_cache_sharing(2, ...)` then reports all eight CPUs as sharing one L2.
The draft sets `MAX_CPU_CLUSTERS = 2` and lets the parser use MPIDR AFF1 for
the cluster id, per-cluster maximum core id, and the cluster-offset table,
without defining `HAS_CLUSTER` or enabling the Apple cluster-power paths. The
cluster-offset change is not cosmetic: `cluster_offsets[]` is sized
`MAX_CPU_CLUSTER_PHY_ID + 1` and `LOAD_PMAP_CPU_DATA` in `exception_asm.h`
indexes it by MPIDR AFF1. With one cluster the table has one entry, so a
cluster-1 CPU (`AFF1 = 1`) reads past it before the `MAX_CPUS` sanity check;
with two clusters it holds `{0, 4}` and indexes CPUs `0x0–0x3` and
`0x100–0x103` correctly. The linked objects show the size change directly:
the one-cluster `machine_routines.o` places `_cluster_offsets` at `0x3480` and
the next symbol at `0x3488` (8 bytes), while the two-cluster object places it
at `0x35e8` with the next symbol at `0x35f8` (16 bytes, two `int64_t`
entries). The repo pipeline applied 64 patches and linked a
19,074,544-byte kernel (SHA-256
`41e7699daba56046a77712ce3f61e177aae180da16f298dd754e1537fdb90e1b`); its
prelink candidate is 51,916,800 bytes (SHA-256
`3e70e45286a5e483fc092d91c397d2ce0820db5ca0690dc3a8c94d4aa413bb0c`) with the
same component and binding counts. `machine_routines.o` contains the AFF1
extraction and `cluster_offsets` relocations. This is compile evidence only:
scheduler, processor-set, cache-flush and cluster-power behavior on Amber are
unverified, and the two-cluster choice still needs device evidence.

The tool still reports `loadable = false`, `abi_qualified = false`,
`runtime_qualified = false`, and `instruction_relocation_complete = false`, and
the 30 components are the iPad donor's board drivers. This is a host-only
pipeline/build result. It does not prove an Amber SoC layer, storage, display,
interrupt delivery, or handset boot, and no image was written or run.

## Progress estimate

About 80% of the pre-port investigation is complete. This is a rough estimate
against the requested research criteria, not a percentage of a working iOS
port. The device identity, active boot image, live CPU/PSCI/GIC/timer inputs,
post-handoff memory map, closest Android kernel source, and current UniXNU
candidate are established. The outstanding pre-port work is chiefly the
runtime UEFI/HOB memory map (including the SMEM RAM partition table), ownership
of the display gap before OS handoff, exact Android source provenance, and a
sourced SDM630 layer. Host-side XNU porting has begun with an experimental
machine target, CPU-start prototype, host-only target kernel links, and
donor-kernelcache prelink candidates, and the regular UniXNU driver now builds
and prelinks the SDM630 machine selected from a board file. A complete Amber
platform layer, board profile and device verification remain outstanding. The
2026-12-05 rooted check found no usable RAM-table data in SMEM debugfs. Host
patches now address the early XNU GIC-node and timer-PPI mismatches, while
on-device interrupt ownership and delivery remain first-boot blockers. The
estimate covers research and scoping; it does not mean 80% of the kernel port
has been implemented.

Raw vendor firmware and full device-tree dumps remain outside Git and the
tracker. Keep observations, hypotheses and unknowns separate in every new
entry.

UniXNU's [device repository guide](https://unixnu.com/porting/device-repository)
requires a board configuration, device tree, source pins, and a complete
porting record before a repository is considered a buildable device port.
