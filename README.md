# UniXNU Amber

Early research and porting workspace for the Yandex Phone (Amber). The
repository was forked from the Clover port as a source of reference material;
its Clover board files and drivers are kept under [`references/clover/`](references/clover/).
They are not an Amber configuration and have not been validated on Amber.

## Current status

| Area | Status | Evidence |
| --- | --- | --- |
| Device identification | Documented | [`notes/amber-device.md`](notes/amber-device.md) |
| SoC support fit | Under investigation | [`notes/porting-feasibility.md`](notes/porting-feasibility.md) |
| Android boot image | Active slot verified against matching OTA | The active 64 MiB `boot_b` partition is the matching 2020-07-24 OTA boot image followed by zero padding. The live FDT differs from its stored Amber FDT only in splash size. |
| Memory reservations | Post-handoff layout verified; pre-handoff map open | Android reports the `0x000ff000` splash-to-DFPS gap as System RAM after handoff. Its ownership during UEFI/ABL handoff remains unknown; the runtime UEFI map/HOB is unavailable. |
| Amber board description and build | Not started | No Amber board configuration or build exists in this repository yet. |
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

1. Determine which pre-kernel stage changes the stored splash reservation and
   capture the UEFI memory map/HOB before OS handoff; the live Android map only
   establishes that the gap is System RAM after handoff.
2. Locate a verifiable source archive or build manifest for the matching
   2020-07-24 Android package to pin the exact kernel source commit; the closest
   public board-specific source remains 4.4.205.
3. Locate a matching UniXNU SDM630 shared layer or define what a new one needs;
   keep SDM660 reuse limited to individually checked interfaces.
4. Add an Amber board description and bring-up notes with citations for every
   hardware-specific value, then validate each stage with logs from the actual
   handset before marking it working.

## iOSOnAnd tracker

The phone's current page is [Yandex Phone on iOSOnAnd](https://hackios.appaiproxy.com/device/yandex-phone).
Tracker claims must point to public evidence and must match what has actually
been observed.
