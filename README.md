# UniXNU Amber

Early research and porting workspace for the Yandex Phone (Amber). The
repository was forked from the Clover port as a source of reference material;
its Clover board files and drivers are kept under [`references/clover/`](references/clover/).
They are not an Amber configuration and have not been validated on Amber.

## Current status

| Area | Status | Evidence |
| --- | --- | --- |
| Device identification | Documented | [`notes/amber-device.md`](notes/amber-device.md) |
| Amber board description and build | Not started | No Amber board configuration or build exists in this repository yet. |
| Boot on Amber | Not tested | No bootloader or device partitions have been changed. |
| iOS user interface on Amber | Not tested | No iOS image has been built or booted on this phone. |
| Reference port | Available for study | [`references/clover/README.md`](references/clover/README.md) |

## Device

The connected handset identifies as YNDX-000SB, codename Amber. The Android
properties report the SDM660 platform family while the CPU identifies itself
as Qualcomm SDM630. See the device note for observations, sources, and open
hardware questions. No phone serial number or account data is recorded here.

## Next work

1. Compare the public Amber device tree and read-only device inventory to
   identify board-specific hardware and boot constraints.
2. Select a porting base only after checking its architecture, memory, storage,
   and boot assumptions against Amber.
3. Add an Amber board description and bring-up notes with citations for every
   hardware-specific value.
4. Validate each stage with logs from the actual handset before marking it
   working.

## iOSOnAnd tracker

The phone's current tracker page is linked from the root `AGENTS.md` once the
tracker entry has been created. Tracker claims must point to public evidence
and must match what has actually been observed.
