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
| Amber XNU kernel work | Experimental SDM630 target with ArmCpu linked on host; not boot-tested | A scratch XNU tree produced a 17,870,416-byte arm64 Mach-O executable; a second manual link force-loaded the `ArmCpu` archive and produced a 17,818,200-byte executable. Both have iOS load commands; the second contains ArmCpu symbols. Hashes and build limits are in [`notes/porting-feasibility.md`](notes/porting-feasibility.md). The target uses eight CPUs and an Affinity1 reset-vector path; live Android maps them to two four-core Affinity1 groups. The optional Cortex-A53 SMPEN write remains disabled because EL3 access permissions at handoff are unknown. In a disposable UniXNU worktree, the machine-selection and component-record patches compose, and the normal `build-arm-driver.py ArmCpu` step builds the SDM630 adapter archive. UniXNU already has a normal `XNU_ARMCPU=1` force-load path; the full Amber Make build and prelink have not yet consumed the archive. The SDM630 platform layer, Amber prelink inputs, complete board payload, and device boot remain unimplemented. |
| Early GIC and timer setup | XNU GICv3 path host-linked; ArmCpu INTID 19 adapter compiles and links in a manual host link | Amber exports `/arm-io/intc` and uses timer INTID 19. The early XNU GICv3 path is in the host-linked SDM630 target. The regular ArmCpu archive builder has now compiled the drafted timer adapter using the SDM630 compile record and passed its arm64/iOS object audit. A separate manual scratch link includes an ArmCpu archive and a null sleep-hook default; UniXNU's kernel script already force-loads the archive when `XNU_ARMCPU=1`. Runtime Group 0/Group 1 ownership and timer interrupt behavior remain unverified. |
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
   specific compile-record lookup. Then move CPU startup into a pinned
   SDM630 SoC layer, resolve the one-scheduler-cluster model, establish SMPEN
   access before enabling caches, apply and build-check the ArmCpu timer
   adapter so INTID 19 reaches the normal `rtclock_intr()` path, resolve XNU's
   `/arm-io/gic` lookup, add the
   sourced `ArmCpu` platform hook, and keep sleep disabled until its wake path
   is implemented.
2. Determine which pre-kernel stage changes the stored splash reservation and
   capture the UEFI memory map/HOB before OS handoff; the live Android map only
   establishes that the `0x000ff000` gap is System RAM after handoff.
3. Locate a verifiable source archive or build manifest for the matching
   2020-07-24 Android package to pin the exact kernel source commit; the closest
   public board-specific source remains 4.4.205.
4. Locate a matching UniXNU SDM630 shared layer or define what a new one needs;
   keep SDM660 reuse limited to individually checked interfaces.
5. Add an Amber board description and bring-up notes with citations for every
   hardware-specific value, then validate each stage with logs from the actual
   handset before marking it working.

## iOSOnAnd tracker

The phone's current page is [Yandex Phone on iOSOnAnd](https://hackios.appaiproxy.com/device/yandex-phone).
Tracker claims must point to public evidence and must match what has actually
been observed.
