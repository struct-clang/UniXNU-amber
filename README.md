# UniXNU Amber

Early research and porting workspace for the Yandex Phone (Amber). The
repository was forked from the Clover port as a source of reference material;
its Clover board files and drivers are kept under [`references/clover/`](references/clover/).
They are not an Amber configuration and have not been validated on Amber.

## Current status

| Area | Status | Evidence |
| --- | --- | --- |
| Device identification | Documented | [`notes/amber-device.md`](notes/amber-device.md) |
| SoC support fit | SDM630 platform layer still needed | [`notes/porting-feasibility.md`](notes/porting-feasibility.md) |
| Android boot image | Active slot verified against matching OTA | The active 64 MiB `boot_b` partition is the matching 2020-07-24 OTA boot image followed by zero padding. The live FDT differs from its stored Amber FDT only in splash size. |
| Memory reservations | Post-handoff layout and static XBL map documented; runtime HOB remains unknown | Android reports the `0x000ff000` splash-to-DFPS gap as System RAM after handoff. Active XBL's embedded config specifies a 36 MiB display reservation, while the live FDT reserves 35 MiB plus the final 4 KiB DFPS page. Rooted Android exposes SMEM debugfs, but `smem/mem` reports `SMEM_HEAP_INFO is NULL`; it does not provide the RAM partition table or runtime UEFI map. The map probe still needs a supported launch and on-device capture. |
| Minimal ADT inputs | Host prototype compiled | [`drafts/amber-platform-minimal.dts`](drafts/amber-platform-minimal.dts) compiles and generates an ADT with eight CPUs, PSCI SMC, and the live GIC registers; it is not a full board tree. |
| Amber XNU kernel work | Experimental SDM630 target with ArmCpu and ArmDTPlatform force-loaded through Make; donor prelink candidate assembled; not boot-tested | The patched `build-xnu-4k-baseline.sh` Make path produced a 19,186,544-byte arm64 Mach-O executable with iOS 17.0 metadata, `__start`, both driver classes, and the actual sleep-hook definition. Its hash and exact build limits are in [`notes/porting-feasibility.md`](notes/porting-feasibility.md). Both driver archives were built through the normal component builder using the SDM630 compile record. The target uses eight CPUs and an Affinity1 reset-vector path; live Android maps them to two four-core Affinity1 groups. The optional Cortex-A53 SMPEN write remains disabled because EL3 access permissions at handoff are unknown. The pinned iPadOS `17.7.11-21H461` kernelcache was located and its `f18b4d…2969de7` hash matched; the profile prelink then assembled a 52,031,488-byte candidate that retains the SDM630 `__start` and binds 69,294 pointers, but the prelink tool marks it unqualified and the 30 components are iPad drivers. This image has not been booted; the SDM630 SoC layer, Amber board/profile, boot payload, and device verification remain incomplete. |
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

1. Integrate and build-check the proposed [machine-selection patch](drafts/unixnu-machine-config-selection.patch)
   in the regular UniXNU build path, including the ArmCpu archive's machine-
   specific compile-record lookup. The disposable Make build now contains the
   INTID 19 adapter and corrected early Group 0 mask, but no interrupt has been
   observed. Next, move CPU startup into a pinned SDM630 SoC layer, resolve the
   one-scheduler-cluster topology, establish SMPEN access before enabling
   caches, integrate a complete board/profile path, and keep sleep disabled
   until its wake path is implemented.
2. Replace the donor prelink evidence with an Amber-viable driver path. The
   pinned iPadOS 17.7.11 kernelcache now matches its profile hash and the
   profile prelink parameters assemble against the SDM630 kernel, but its 30
   components are iPad board drivers and the tool output is deliberately
   unqualified. Next, integrate the machine selector through `unixnu build`,
   then define which platform components can be replaced by an SDM630/Amber
   layer instead of relying on the donor bundle.
3. Determine which pre-kernel stage changes the stored splash reservation and
   capture the UEFI memory map/HOB before OS handoff; the live Android map only
   establishes that the `0x000ff000` gap is System RAM after handoff.
4. Locate a verifiable source archive or build manifest for the matching
   2020-07-24 Android package to pin the exact kernel source commit; the closest
   public board-specific source remains 4.4.205.
5. Locate a matching UniXNU SDM630 shared layer or define what a new one needs;
   keep SDM660 reuse limited to individually checked interfaces.
6. Add an Amber board description and bring-up notes with citations for every
   hardware-specific value, then validate each stage with logs from the actual
   handset before marking it working.

## iOSOnAnd tracker

The phone's current page is [Yandex Phone on iOSOnAnd](https://hackios.appaiproxy.com/device/yandex-phone).
Tracker claims must point to public evidence and must match what has actually
been observed.
