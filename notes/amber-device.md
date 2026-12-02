# Amber device inventory

This note records a read-only inspection of a connected Yandex Phone on
2026-12-02 and public source research. The phone was briefly rebooted to
bootloader for read-only fastboot queries, then returned to Android. No
bootloader settings or partitions were changed.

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
| Android-visible memory | `/proc/meminfo`: `MemTotal=3830440 kB`, `CmaTotal=163840 kB` |
| Android | Android 10, LineageOS 17.1-based build |
| Physical display mode | 1080 × 2160 |
| Runtime graphics | Qualcomm Adreno 508, OpenGL ES 3.2 |
| Touch input device | `himax-touchscreen`; ABS_MT X 0–1080, Y 0–2160, 10 slots |
| Touch I²C binding | `/sys/bus/i2c/devices/4-0048`, driver `himax_tp` |
| Partition layout | A/B boot, system, and vendor entries are present in by-name listing |
| Boot firmware partition labels | `xbl_a`, `xbl_b`, `abl_a`, `abl_b`; no standalone `uefi` label |
| AVB state | `orange` |
| Fastboot product | `Yandex_Phone` |
| Fastboot kernel interface | `uefi` |
| Fastboot lock and secure variables | `unlocked: yes`; `secure: yes` |
| Active slot | `b` of 2 |
| Boot partition size | `boot_a` and `boot_b`: 64 MiB each |
| Bootloader version | `8710-01` |
| ADB root access | `adb root` was denied by a system setting; the ADB shell remains UID 2000 (`shell`) |

## Read-only probe provenance

Android values above were read over ADB; the fastboot values were queried after
`adb reboot bootloader`. Queries included `getprop` for product, board, and SoC
properties; `cat /sys/devices/soc0/soc_id` and `machine`; `wm size`;
`dumpsys SurfaceFlinger` filtered for GLES; and `getevent -lp` for input-device
names and capabilities. `getevent -lp` lists metadata only; no touch events
were collected. `readlink /sys/bus/i2c/devices/4-0048/driver` returned
`../../../../../bus/i2c/drivers/himax_tp`. The normal shell was denied access to
`/proc/device-tree/compatible` and `/proc/cmdline`, so they were left unread.
`cat /proc/meminfo` reported the aggregate memory values above; these do not
identify the physical RAM base or its reserved ranges.

The read-only command `ls -1 /dev/block/by-name` showed the bootloader labels
listed above; partition contents were not read. The absence of a `uefi` label
does not identify which partition contains the UEFI firmware volume or drivers.
To compare the local package with the active slot, the phone was briefly
rebooted to fastboot and `fastboot fetch xbl_b ...` was attempted after
confirming slot `b`. Fastboot returned `Unable to get max-fetch-size. Device
does not support fetch command.` No partition data transferred. The phone was
returned to Android and ADB became available again.

Fastboot returned `kernel: uefi`; this is a bootloader variable observation,
not proof that an external UEFI image or UniXNU can boot. Its `is-userspace`
variable was unsupported. The `secure: yes` value is recorded literally; its
precise security semantics are not inferred here. The device was returned to
Android with `fastboot reboot`, and ADB confirmed it online afterward. No
unlock, image-boot, erase, or flash command was issued.

The build reports `ro.build.type=userdebug` and `ro.debuggable=1`, but `adb root`
returned `ADB Root access is disabled by system setting`. A normal `adb shell
id` afterward reported `uid=2000(shell)`. No setting was changed, and no
bootloader partition contents were read.

## Local stock-firmware package inspection

A user-provided stock-firmware archive (`stock-firmware-2020-10-23.tar.bz2`)
was inspected on the host. Only its `abl.img` and `xbl.img` members were
extracted to temporary storage; neither binary was added to this repository.
The images identify as 32-bit ARM ABL and 64-bit AArch64 XBL ELF executables.
Their SHA-256 digests are `d334e6db277af075f734aaab23f9c3783c633fca233468fe2999a0a414f5f4ce`
and `cc713cfd89c7a45ced3aec8450feefd98355f4f4ab583357d3bbf72c147210ea`,
respectively.

Both ELFs contain a structurally bounded, checksum-valid UEFI firmware volume:
the ABL volume starts at file offset `0x3000` and has length `0x22000`; the
XBL volume starts at `0x7e6c0` and has length `0x1b5800`. XBL strings include
UEFI-core startup messages and Qualcomm `Sdm660Pkg` build paths. This makes
the package's XBL the first identified local source for the stock UEFI code.
It does not prove that this archive matches every firmware revision or slot on
the connected handset, nor does the file offset establish the runtime load
address, available services, or a UniXNU-compatible Mu-Silicium firmware
volume. No XBL/ABL image was flashed or booted.

XBL's embedded platform configuration strings include these candidate memory
entries:

| Label | Base | Length | XBL entry type |
| --- | ---: | ---: | --- |
| Kernel | `0x80000000` | `0x05800000` | `Reserv` |
| DXE Heap | `0x94000000` | `0x09400000` | `Conv` |
| Display Reserved | `0x9d400000` | `0x02400000` | `LdData` |
| FV Region | `0x9f800000` | `0x00200000` | `BsData` |
| ABOOT FV | `0x9fa00000` | `0x00200000` | `Reserv` |
| UEFI FD | `0x9fc00000` | `0x00300000` | `BsData` |
| UEFI Stack | `0x9ff90000` | `0x00040000` | `BsData` |

These are strings embedded in the supplied XBL image, including an entry named
`UEFI FD`; they are not a captured live UEFI memory map or verified firmware
HOB. The UEFI FD range is a candidate base/size for investigation, not an
Amber board setting. Android reports 3,830,440 kB total memory and 163,840 kB
CMA, but those totals do not independently confirm the listed physical ranges.

The ABL and XBL images contain `YandexPhone1` and `YANDEX LLC` identity strings,
and XBL includes the build label `BOOT.XF.1.4-00270-S660LZB-2` under an `8710`
official-build path. The connected phone's earlier fastboot query reported
bootloader version `8710-01`, which is a broad family/version match. These
strings were not cryptographically validated and do not prove that the local
images are byte-for-byte identical to the handset's active firmware slots.

The archive also contains a 53,604,352-byte `boot.img`. Its Android header
reports version 1, 4096-byte pages, a kernel size of `0x2ce4a31`, and a
ramdisk size of `0x637b8e`; the second-stage image size is zero. Its SHA-256
digest is `97c67fa5f0e0a01de4a85d5d9b598077be119cf5de6815a7e742074d6760b14e`.
The command line identifies a Qualcomm Android boot and a `user` build
variant. These are stock-package packaging clues, not a confirmed description
of the handset's currently installed boot image or the settings required by
an Amber UniXNU image. The stock kernel and ramdisk were not extracted.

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
also remains unknown. No device root access was used and no raw device-tree
files were copied.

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
- What boot chain and verified boot constraints apply to this handset? Fastboot
  reports `unlocked: yes` and `secure: yes`; this alone does not establish all
  boot-chain behavior.
- Which boot firmware partition on the connected handset matches the local
  stock package? Vendor identity strings and the `8710` build label broadly
  match the phone's earlier `8710-01` fastboot report, but the phone's
  `xbl_a`/`xbl_b` contents have not been read; ADB root is disabled on this
  build. Exact package-to-device revision identity is unverified.
- Can an Amber-specific image be temporarily booted without changing persistent
  partitions? No Amber image exists yet, and temporary boot has not been tried.
- Is any existing UniXNU kernel or userspace build compatible with Amber? This
  has not been demonstrated.
