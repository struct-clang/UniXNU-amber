# Amber device inventory

This note records a read-only inspection of a connected Yandex Phone on
2026-12-02 and public source research. The phone was not rebooted, unlocked,
flashed, or written to during inspection.

## Observed on the connected phone

| Item | Observation |
| --- | --- |
| Model property | `YNDX-000SB` |
| Codename | `Amber` |
| Board platform property | `sdm660` |
| SoC sysfs identity | `soc_id=318`, `machine=SDM630` |
| `ro.soc.model` | Empty |
| CPU hardware string | `Qualcomm Technologies, Inc SDM630` |
| CPU cores | 8 × Cortex-A53, ARMv8-A |
| Android | Android 10, LineageOS 17.1-based build |
| Physical display mode | 1080 × 2160 |
| Runtime graphics | Qualcomm Adreno 508, OpenGL ES 3.2 |
| Touch input device | `himax-touchscreen`; ABS_MT X 0–1080, Y 0–2160, 10 slots |
| Touch I²C binding | `/sys/bus/i2c/devices/4-0048`, driver `himax_tp` |
| Partition layout | A/B boot, system, and vendor entries are present in by-name listing |
| AVB state | `orange` |
| Bootloader lock | Unknown; inspected properties did not establish the lock state |

## Read-only probe provenance

The live values above were read over ADB without rebooting or changing the
phone. Queries included `getprop` for product, board, and SoC properties;
`cat /sys/devices/soc0/soc_id` and `machine`; `wm size`;
`dumpsys SurfaceFlinger` filtered for GLES; and `getevent -lp` for input-device
names and capabilities. `getevent -lp` lists metadata only; no touch events
were collected. `readlink /sys/bus/i2c/devices/4-0048/driver` returned
`../../../../../bus/i2c/drivers/himax_tp`. The normal shell was denied access to
`/proc/device-tree/compatible`, so it was left unread.

The Android `sdm660` platform property and the CPU's `SDM630` hardware string
are both retained as observations. The live sysfs identity (`soc_id=318`,
`machine=SDM630`) agrees with the CPU hardware string and the LineageOS Amber
README's Qualcomm Snapdragon 630 (`sm630`) identification. The Linux Qualcomm
SoC ID table maps 318 to SDM630. The device's `BoardConfig.mk` sets
`TARGET_BOARD_PLATFORM := sdm660` and uses a `kernel/yandex/sdm660` source
directory. This supports the interpretation that `sdm660` is the Android BSP
platform label; it does not change the device tree's Snapdragon 630 identity.
The AVB color alone does not establish whether the bootloader is unlocked.

## Public hardware references

The public [LineageOS Amber device tree](https://github.com/LineageOS/android_device_yandex_Amber)
and [LineageOS device page](https://wiki.lineageos.org/devices/Amber/install/)
are useful sources for the device's Android support. Its device README lists a
Snapdragon 630, 8 × Cortex-A53, Adreno 508, 4 GB LPDDR4, 64 GB eMMC, a 5.65-inch
1080 × 2160 display, and WCD9340 audio codec. The `BoardConfig.mk` uses the
`sdm660` Android platform target and kernel source path. These project sources
are useful leads, but exact board revisions still need confirmation before
using them as implementation constants. Public tree data references `qcwcn`
Wi-Fi and `cherokee` Bluetooth stacks; those labels do not identify exact radio
parts.

The exact display panel and Himax assembly variant remain unconfirmed on this
handset. Amber's public kernel source selects an HX83112A Truly panel in its
Yandex SDM630 device tree, but the normal ADB shell could not read
`/proc/device-tree/compatible` to verify the loaded tree. The Wi-Fi combo chip
also remains unknown. No elevated access was used and no raw device-tree files
were copied.

## Porting references

The [UniXNU Clover port](https://github.com/qine233/UniXNU-clover) is an
SDM660-family reference, not a drop-in port. Its board-specific code remains
under `references/clover/`. The public
[UniXNU Lavender port](https://github.com/Chromitsune/UniXNU-Lavender) is a
phone-form-factor comparison, also based on different hardware. No Amber port
entry or Amber-specific boot result has been found.

## Open questions

- Which exact SoC/board identifier should the Amber board description use?
- Which display panel, touch controller, and radio chips are fitted in this unit?
- What boot chain and verified boot constraints apply to this handset?
- Can an Amber-specific image be safely tested without changing persistent
  partitions? This has not been tested.
- Is any existing UniXNU kernel or userspace build compatible with Amber? This
  has not been demonstrated.
