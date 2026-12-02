# Amber porting feasibility

Research snapshot: 2026-12-02. This is a source review, not a build or device
boot result.

## Platform identity

The connected-device inspection recorded the Android platform property as
`sdm660` and the CPU hardware string as `Qualcomm Technologies, Inc SDM630`.
The [LineageOS Amber README](https://github.com/LineageOS/android_device_yandex_Amber)
identifies the handset as Snapdragon 630 (`sm630`). Its
[`BoardConfig.mk`](https://github.com/LineageOS/android_device_yandex_Amber/blob/lineage-18.1/BoardConfig.mk)
sets `TARGET_BOARD_PLATFORM := sdm660` and points to `kernel/yandex/sdm660`.
The best current reading is that `sdm660` names the Android BSP platform tree,
while the phone's SoC is SDM630. This interpretation is grounded in those
sources and should be checked against the vendor device tree before assigning
UniXNU SoC ownership.

## UniXNU starting point

The current [UniXNU device registry](https://github.com/UniXNU/UniXNU/blob/main/devices.toml)
contains SDM660 references such as the Xiaomi Mi Pad 4 (`clover`); it contains
no Amber or SDM630 entry at the time of this review. The Clover source in
`references/clover/` is therefore a nearby platform-family reference, not a
ready Amber board port. Its board file, device tree, drivers, firmware choices,
and results must not be copied as Amber facts.

UniXNU's [SoC support guide](https://unixnu.com/porting/soc-support) says to
compare SoC resources and platform operations, then either select a matching
shared SoC repository or create one before finishing the device repository.
The SDM660 Android platform naming makes the Clover and other SDM660 ports useful
comparison material. It does not prove that their controller revisions,
register maps, interrupt wiring, firmware interfaces, or CPU description match
Amber.

## Current conclusion

| Question | Finding |
| --- | --- |
| Is there an Amber-specific UniXNU port? | None found in the current UniXNU device registry. |
| Is the SDM660 reference directly reusable? | Unknown. The phone's device sources identify Snapdragon 630 while Android uses an SDM660 platform tree name. Hardware compatibility has not been established. |
| Is an Amber `board.toml` ready to write? | No. The matching shared SoC source and board-level inputs have not been verified. |
| Has UniXNU booted on Amber? | No boot has been attempted. |
| Is the handset currently available over ADB? | No. A later `adb devices -l` check reported no devices attached. |

## Next investigation

1. Inspect the public Amber DTS and kernel source for the CPU topology,
   interrupt controller, timers, memory map, IOMMUs, and peripheral controller
   revisions.
2. Compare those source-defined resources with the SDM660 UniXNU reference
   layer, documenting each match and mismatch.
3. Use a live ADB/device-tree capture only when the phone is available, and
   keep raw vendor data out of Git and the tracker.
4. Create an Amber board configuration only after the SoC source and board
   inputs are sourced and reviewed.

UniXNU's [device repository guide](https://unixnu.com/porting/device-repository)
requires a board configuration, device tree, source pins, and a complete
porting record before a repository is considered a buildable device port.
