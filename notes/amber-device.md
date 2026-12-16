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
| Live device-tree identity | Compatible: `qcom,sdm630-mtp`, `qcom,sdm630`, `qcom,mtp`; model: `Qualcomm Technologies, Inc. SDM 630 PM660 + PM660L MTP` |
| `ro.soc.model` | Empty |
| CPU hardware string | `Qualcomm Technologies, Inc SDM630` |
| CPU cores | 8 × Cortex-A53, ARMv8-A |
| CPU MIDR | All eight report implementer `0x51`, variant `0xa`, part `0x801`, revision `4`; the pstore console reports boot CPU physical `0x100` and `0x51af8014` |
| Handoff exception level | The stock kernel log reports `CPU: All CPU(s) started at EL1` |
| Android-visible memory | `/proc/meminfo`: `MemTotal=3830440 kB`, `CmaTotal=163840 kB` |
| Live device-tree memory banks | `0x80000000/0x80000000` and `0x100000000/0x7e4c0000` (base/size) |
| Live device-tree GICv3 registers | Distributor `0x17a00000/0x10000`; redistributor `0x17b00000/0x100000`; stride `0x20000` |
| Live ARM architectural timer | `19.2 MHz` (`0x124f800`); virtual timer is GIC PPI 3 (INTID 19) |
| Live eMMC boot controller | `qcom,sdhci-msm-v5`; host `0x0c0c4000/0x1000`, command queue `0x0c0c5000/0x1000`, SPIs 110 and 112, 8-bit bus |
| Live display panel selector | Linux boot arguments select HX83112A Truly 1080p video configuration; the physical module remains unverified |
| Live display splash reservation | `0x9d400000/0x02300000` (base/size) |
| Android runtime | Release 10, SDK 29; `ro.lineage.version=Optimized-LineageOS-17.1-20200724-Version`; display ID `Optimized-LineageOS-17.1-Version-`; build type `userdebug` |
| Android fingerprint metadata | `ro.build`, `ro.bootimage`, `ro.vendor`, and `ro.system` fingerprints all report `Yandex/Amber/Amber:9/8710.2.A.0031.20190808/08081733:user/release-keys`; their Android 9 tag conflicts with runtime release 10 and is treated as inherited/base metadata |
| Android security patch property | `2020-07-05` |
| Linux kernel | `4.4.206-Amber@aosp+`, AArch64; build date `2020-07-23` |
| Active boot properties | `ro.boot.bootdevice=c0c4000.sdhci`; `ro.boot.slot_suffix=_b`; `ro.boot.verifiedbootstate=orange` |
| DTB/DTBO index properties | `ro.boot.dtb_idx` and `ro.boot.dtbo_idx` are empty; this alone does not establish that no overlay or selection mechanism was used |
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
| ADB root access | On 2026-12-16, supported `adb root` succeeded and restarted adbd as UID 0; `su 0` also grants UID 0, though the `su` SELinux domain cannot read all kernel interfaces |

## Read-only probe provenance

Android values above were read over ADB; the fastboot values were queried after
`adb reboot bootloader`. Queries included `getprop` for product, board, and SoC
properties; `cat /sys/devices/soc0/soc_id` and `machine`; `wm size`;
`dumpsys SurfaceFlinger` filtered for GLES; and `getevent -lp` for input-device
names and capabilities. `getevent -lp` lists metadata only; no touch events
were collected. `readlink /sys/bus/i2c/devices/4-0048/driver` returned
`../../../../../bus/i2c/drivers/himax_tp`. The normal shell was denied access to
`/proc/device-tree/compatible` and `/proc/cmdline` on the first pass. A later
temporary rooted ADB session read the compatible and model properties. It also
extracted the Linux panel selector from the live FDT without retaining the
full boot-argument string. The raw live flat device tree and decompiled text
were kept in temporary host storage during read-only analysis, then deleted;
neither is included in this repository or the tracker.
`cat /proc/meminfo` reported the aggregate memory values above; these do not
identify the physical RAM base or its reserved ranges.

A later unprivileged ADB check read Android release `10`, SDK `29`, build type
`userdebug`, display ID `Optimized-LineageOS-17.1-Version-`, security-patch
property `2020-07-05`, and kernel release `4.4.206-Amber@aosp+` (AArch64,
built 2020-07-23). The reported build fingerprint contains an Android 9 base
tag (`Yandex/Amber/Amber:9/...`) while `ro.build.version.release` reports 10.
Treat the fingerprint as inherited/base build metadata; it is not evidence
that the currently running OS is Android 9. `adb shell id` reported UID 2000
(`shell`), so this pass used no root access.

A follow-up unprivileged property read returned `ro.lineage.version` as
`Optimized-LineageOS-17.1-20200724-Version`. The `ro.bootimage`, `ro.vendor`,
and `ro.system` fingerprints match the Android 9 Yandex fingerprint above.
`ro.boot.bootdevice` is `c0c4000.sdhci`, consistent with the live eMMC host at
`0x0c0c4000`; `ro.boot.slot_suffix` is `_b`, and
`ro.boot.verifiedbootstate` is `orange`. The `ro.boot.dtb_idx` and
`ro.boot.dtbo_idx` properties are empty, which does not rule out a bootloader
FDT edit or another overlay-selection path.

The by-name `boot_b` entry is a symlink to `/dev/block/mmcblk0p13`. On the
initial unprivileged pass, the shell could not read its first 4096 bytes or the
kernel log. In a later session the user enabled ADB root access for read-only
inspection; the active partition and live FDT were then read without writing
to the phone.

The public SourceForge listing contains
[`lineage-Optimized-LineageOS-17.1-20200724-Version.zip`](https://sourceforge.net/projects/amber-unofficial/files/10/),
dated 2020-07-24. Its name exactly matches the live `ro.lineage.version`.
Only the OTA metadata and boot partition payload ranges were retrieved. The
boot partition was reconstructed locally and its SHA-256
`a576d81d16a91948583a6fdbbec7ddc8a736669307e294d9a9b79af1d3374e22`
matches the digest in the OTA manifest. No full OTA or extracted boot image
was added to this repository.

The reconstructed boot image's compressed kernel reports
`4.4.206-Amber@aosp+` and build time `Thu Jul 23 22:45:34 MSK 2020`, matching
the live `uname -r` and `uname -v`. Its embedded kernel configuration sets
`CONFIG_ARCH_SDM630=y`, `CONFIG_MACH_YANDEX_AMBER=y`, and
`CONFIG_LOCALVERSION="-Amber@aosp"`. Of 79 valid FDT blobs in that kernel
image, one has model `Qualcomm Technologies, Inc. SDM 630 PM660 + PM660L MTP`
and compatibles `qcom,sdm630-mtp`, `qcom,sdm630`, and `qcom,mtp`, matching
the live device-tree identity.

With ADB root enabled, the complete 64 MiB `boot_b` partition was read. Its
SHA-256 is
`f7dc2fd64334148603d524e538cc8c8eab8ef163afa775e6ec5177468a758d6e`. The
first 48,934,912 bytes compare byte-for-byte equal to the reconstructed OTA
boot image and have the manifest-verified SHA-256 above; the remaining
18,173,952 bytes are all zero. This confirms that the matching 2020 OTA boot
image is installed in the active slot, including its single matching Amber
FDT candidate.

The full live `/sys/firmware/fdt` was then read and compared with that embedded
candidate. The model and compatible tuple match. Comparing the complete
`/reserved-memory` sections shows exactly one difference: the live
`splash_region@9d400000/reg` size is `0x02300000` instead of the stored DTB's
`0x023ff000`; all other reserved-memory `reg` properties match. The live
`/proc/iomem` reports `0x94b00000–0xafffffff` as System RAM, which includes the
`0x9f700000–0x9f7fefff` interval between splash and DFPS. The kernel log
confirms a 35 MiB splash reservation and a 4 KiB DFPS node. It also shows
Linux allocating an 8 MiB Venus CMA region at `0x9f800000` after handoff.
Thus Android's final memory map treats the 0x000ff000 interval as
Linux-managed System RAM; this does not establish its ownership before the
UEFI-to-ABL/kernel handoff or make it a safe UniXNU allocation.

The later public board-specific source implements `/sys/firmware/fdt` as a
read of `initial_boot_params` and CRC-checks the blob before exposing it
([`drivers/of/fdt.c` at `a054ec2`](https://github.com/LineageOS/android_kernel_yandex_sdm660/blob/a054ec2ac9b403ea9ae0bd3501471726c640d749/drivers/of/fdt.c#L1195-L1219)).
That confirms Linux exposes the tree it received from the boot chain. Active
ABL disassembly now identifies a pre-kernel routine capable of the observed
splash update; the routine's runtime success and the exact selected DTB remain
unverified. The public kernel source is 4.4.205 while the installed kernel is
4.4.206, so it remains supporting context rather than the exact source.

After the reads, `adb unroot` restarted ADB as non-root; `adb shell id`
confirmed UID 2000 (`shell`). No device partition or setting was changed by
the diagnostic session.

Rooted debugging was enabled for read-only access to the live device-tree
memory properties, then used for the boot partition and FDT reads above. Root
`#address-cells` and `#size-cells` both reported `00 00 00 02`. The raw `memory/reg` bytes were
`00 00 00 00 80 00 00 00 00 00 00 00 80 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00 7e 4c 00 00`,
decoding to banks `0x80000000/0x80000000` and `0x100000000/0x7e4c0000`
(base/size). `reserved-memory/splash_region@9d400000/reg` returned
`00 00 00 00 9d 40 00 00 00 00 00 00 02 30 00 00`, decoding to
`0x9d400000/0x02300000`. The live compatible tuple identifies the SDM630 MTP
tree family, but does not identify its exact source revision. After collection,
`adb unroot` restarted adbd as UID 2000 (`shell`); this changed the ADB daemon
mode, not the phone's root-debugging setting. Linux exposes
`/sys/firmware/fdt` on this build but no `/sys/firmware/efi` memory-map
directory, so the runtime UEFI memory map/HOB remains unavailable.

On 2026-12-05, the phone was again visible over USB ADB. `adb shell id`
reported UID 2000, while `adb shell su 0 id` reported UID 0. The root-readable
`/sys/kernel/debug/smem/mem` endpoint returned `SMEM_HEAP_INFO is NULL`; its
`version` endpoint listed legacy SMEM/proc-comm version slots but no RAM
partition-table contents or UEFI map. This is a verified limitation of the
exposed debugfs interface, not evidence that the SMEM RAM partition table is
absent. It does not resolve the runtime HOB or the splash-gap owner.
The observed `mem` behavior is consistent with Qualcomm's later
[`smem_debug.c` implementation](https://android.googlesource.com/kernel/msm/%2B/android-msm-bluecross-4.9-pie-qpr1/drivers/soc/qcom/smem_debug.c),
which reads the legacy allocation heap; that 4.9 source is a reference, not
the exact source for Amber's 4.4.206 kernel.

The saved live FDT decompilation reports eight enabled CPU nodes. Their MPIDR
affinities are `0x0–0x3` and `0x100–0x103`; `/cpus/cpu-map` groups those sets
into two four-core clusters. Each node uses `compatible = "arm,armv8"` and
`enable-method = "psci"`. The root `/psci` node reports `arm,psci-1.0` with
`method = "smc"`. The architectural timer frequency is 19.2 MHz and its
`interrupts` cells are `<1 1 0xf08>, <1 2 0xf08>, <1 3 0xf08>, <1 0 0xf08>`.
The ARM timer binding orders these as secure physical, non-secure physical,
virtual, then hypervisor physical timer interrupts. The virtual timer therefore
uses PPI number 3, which maps to GIC INTID 19. The raw flags cell is recorded
without interpreting its trigger semantics. These are live-tree values; they
establish the firmware handoff interface but do not by themselves establish
XNU CPU-start behavior or usable sleep support.

Selected live `reserved-memory/*/reg` properties decoded as follows:

| Node | Base | Size |
| --- | ---: | ---: |
| `wlan_msa_guard@85600000` | `0x85600000` | `0x00100000` |
| `wlan_msa_mem@85700000` | `0x85700000` | `0x00100000` |
| `removed_region0@85800000` | `0x85800000` | `0x03700000` |
| `modem_fw_region@8ac00000` | `0x8ac00000` | `0x07e00000` |
| `adsp_fw_region@92a00000` | `0x92a00000` | `0x01e00000` |
| `pil_mba_region@94800000` | `0x94800000` | `0x00200000` |
| `buffer_region@94a00000` | `0x94a00000` | `0x00100000` |
| `splash_region@9d400000` | `0x9d400000` | `0x02300000` |
| `dfps_data_mem@0x9f7ff000` | `0x9f7ff000` | `0x00001000` |
| `ramoops_region@b0000000` | `0xb0000000` | `0x00400000` |

`/proc/iomem` listed Linux System RAM windows at
`0x80000000–0x855fffff`, `0x88f00000–0x8abfffff`,
`0x94b00000–0xafffffff`, and `0xb0400000–0x17e4bffff`; it listed persistent
RAM at `0xb0000000–0xb03fffff`. The `removed_region0` ends at `0x88f00000`,
and the modem/ADSP/pil/buffer reservations end at `0x94b00000`, matching the
next Linux System RAM boundaries. The XBL `Kernel` region ends at
`0x85800000`, where `removed_region0` starts. The display reservation remains
different: the live splash region is 1 MiB shorter than the XBL `Display
Reserved` entry, and `dfps_data_mem` occupies only the last 4 KiB of that
extra MiB. Treat all UEFI allocations as candidates until the runtime HOB is
available.

The read-only command `ls -1 /dev/block/by-name` showed the bootloader labels
listed above. The absence of a `uefi` label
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

The build reports `ro.build.type=userdebug` and `ro.debuggable=1`. At the first
probe, `adb root` returned `ADB Root access is disabled by system setting`, and
`adb shell id` reported `uid=2000(shell)`.

### 2026-12-06 read-only session

The handset was visible over USB ADB again
(`product:lineage_Amber`, `model:YNDX_000SB`). `adb shell id` reported UID 2000
(`shell`) and `adb shell 'su 0 id'` reported UID 0; `getenforce` reported
`Enforcing`. No reboot, bootloader entry, image boot, erase, or flash command
was issued in this session.

The live `/sys/firmware/fdt` was read again and is byte-identical to the
previously saved 304,997-byte tree (SHA-256
`5406abaed457f49d5ea4a0b56992153cd6b5c22ee27b55bc09b9989854909837`). The
previous boot's pstore console was copied from
`/sys/fs/pstore/console-ramoops-0` (97,394 bytes, SHA-256
`9de749aac3b59893fa9e14a9d4192ebeecb2d01bbbe538993f3bf7aab255c79e`). Its
early lines report:

- `Booting Linux on physical CPU 0x100`; `Boot CPU: AArch64 Processor
  [51af8014]`; machine `Qualcomm Technologies, Inc. SDM 630 PM660 + PM660L
  MTP`.
- `psci: PSCIv1.0 detected in firmware`, standard PSCI v0.2 function IDs,
  `SMC Calling Convention v1.0`, and `MIGRATE_INFO_TYPE not supported`.
- `Architected cp15 and mmio timer(s) running at 19.20MHz (virt/virt)`.
- `Brought up 8 CPUs`, `SMP: Total of 8 processors activated`, `CPU features:
  detected feature: GIC system register CPU interface`, and `CPU: All CPU(s)
  started at EL1`.
- `Built 1 zonelists ... Total pages: 969885` and `Memory:
  3612380K/3941120K available (... 164900K reserved, 163840K cma-reserved)`.

The same log lists five dynamic CMA pools: `adsp_region` 8 MiB at
`0xf6400000`, `qseecom_region` 20 MiB at `0xf6c00000`, `secure_region` 92 MiB
at `0xf8000000`, `linux,cma` 32 MiB at `0xfdc00000`, and `venus_fw_region`
8 MiB at `0x9f800000`. Those pools exactly cover the two otherwise unexplained
`/sys/kernel/debug/memblock/reserved` ranges, `0xf6400000–0xffbfffff` and
`0x9f7ff000–0x9fffffff`. The latter is the 4 KiB `dfps_data_mem` page plus the
8 MiB venus pool, so the `0x000ff000` display gap
(`0x9f700000–0x9f7fefff`) is System RAM after handoff. These are Linux
allocation records, not pre-handoff UEFI descriptors.

`/sys/kernel/debug/memblock/memory` reported the same four System RAM windows
as `/proc/iomem`: `0x80000000–0x855fffff`, `0x88f00000–0x8abfffff`,
`0x94b00000–0xafffffff`, and `0xb0400000–0x17e4bffff`. The reserved list also
includes the kernel image/init ranges at `0x80080000–0x82a51fff`,
`0x83200000–0x8324a764`, `0x83400000–0x83df379b`, and the top-of-RAM ranges
`0x179a6000–0x17e1fffff` and `0x17e263000–0x17e4bffff`.

### 2026-12-16 read-only session

The handset reappeared over USB ADB in Android 10, build
`Optimized-LineageOS-17.1-20200724-Version`, with slot `_b` active and kernel
`4.4.206-Amber@aosp+`. `adb root` successfully restarted the debugging daemon
as UID 0. No reboot, fastboot command, image boot, partition read/write, or
flash was performed. The live FDT remains 304,997 bytes with SHA-256
`5406abaed457f49d5ea4a0b56992153cd6b5c22ee27b55bc09b9989854909837`, byte-
identical to the 2026-12-06 capture. It still exposes the same splash/DFPS nodes;
`dmesg` reports `splash_region` at `0x9d400000` with size 35 MiB and
`dfps_data_mem` at `0x9f7ff000` with a 4 KiB reservation (printed as 0 MiB by
the driver's integer-MiB log). It also logs continuous splash enabled and
`splash mem child node is not present`.

`/proc/iomem` and `/sys/kernel/debug/memblock/memory` report these four
post-handoff System RAM intervals:

- `0x80000000–0x855fffff`
- `0x88f00000–0x8abfffff`
- `0x94b00000–0xafffffff`
- `0xb0400000–0x17e4bffff`

The third interval covers `0x9f700000–0x9f7fefff`, confirming that the
`0x000ff000` gap after the 35 MiB splash and before the DFPS page is Linux
System RAM after handoff. `/sys/kernel/debug/memblock/reserved` starts the
related reserved span at `0x9f7ff000` and ends it at `0x9fffffff`, matching the
DFPS page plus the 8 MiB `venus_fw_region`. The debugfs map and `dmesg` are
post-handoff evidence only; `/sys/firmware/efi` remains absent, so the runtime
UEFI map and HOB contents are still unavailable from Android.

The read-only partition listing confirms `xbl_a`/`xbl_b` are
`mmcblk0p1`/`mmcblk0p2` (3,584 KiB each) and `abl_a`/`abl_b` are
`mmcblk0p32`/`mmcblk0p33` (1,024 KiB each). The full active `xbl_b`
partition is 3,670,016 bytes (SHA-256
`9b45fc55dd535442b7b403da58f2941a2da14ad53c8954695a389db121f66890`) and the
full active `abl_b` partition is 1,048,576 bytes (SHA-256
`ceb131b0a1a192ef90f640fbd8594f3b35a5d4111e429ec2d1ab9d72aff7b6c1`); both
are read-only copies held in temporary host storage, not repository files.

Read-only checks of the bootloader log carriers found no memory map. The
`logfs` partition (`mmcblk0p42`, 8 MiB) is an empty FAT12 volume with only a
`LOGFS` volume label and an all-zero data area; `logdump` (`mmcblk0p59`,
64 MiB) is entirely zero; and `/sys/kernel/debug/smem_log/dump_sym` contains
modem `QCSI`/`QCCI` traffic rather than XBL/UEFI records. These are negative
results for the pre-handoff map, not proof that no firmware log exists
elsewhere. The device later dropped off ADB, so no further reads were possible
in this session.

### ABL splash reservation fixup

Static analysis of the active ABL's extracted AArch64 `LinuxLoader` explains
how the live splash size can diverge from the selected DTB. The inner PE image
has SHA-256
`2b37be391b70d687b120471f95874dde606e63fd057c974f76230a8f03b250f5`. Its
disassembly contains a single routine with the same diagnostic strings and
control flow as Qualcomm's public
[`UpdateSplashMemInfo()` implementation](https://gitlab.com/Codeaurora/abl_tianocore_edk2/-/blob/7cbbe2bcdf354c1a65712b040b2c0763f26f08f1/QcomModulePkg/Library/BootLib/UpdateDeviceTree.c)
(branch `uefi.lnx.6.4.9.r1-rel`, commit
`7cbbe2bcdf354c1a65712b040b2c0763f26f08f1`). This is a matching reference
implementation, not proof that the vendor built ABL from that exact commit.

The routine reads the UEFI variable `DisplaySplashBufferInfo`, finds
`/reserved-memory/splash_region`, requires a 16-byte `reg` property in the
format `<0x0 FBAddress 0x0 FBSize>`, replaces the address and size cells with
`uFrameAddr` and `uFrameSize`, then writes the property in place. The active
binary includes the corresponding `GetVariable` path, 16-byte size check,
before/after diagnostics, and write path. This verifies that ABL has a
pre-kernel fixup capable of producing the live `0x9d400000/0x02300000` node.
It makes the display-buffer size supplied through that UEFI variable the
leading explanation for the 35 MiB result.

The phone-side live FDT and Android memory map do not show whether this
routine succeeded during the captured boot, what `uFrameSize` contained, or
whether the resulting HOB reservation matched the updated FDT. The `0x000ff000`
gap is still verified only as System RAM after Linux handoff; do not treat it
as pre-handoff free memory. A runtime ABL log or pre-kernel capture is still
needed to close those points.

## Local stock-firmware package inspection

A user-provided stock-firmware archive (`stock-firmware-2020-10-23.tar.bz2`)
was inspected on the host. Its `abl.img`, `xbl.img`, and `boot.img` members
were extracted to temporary storage for read-only inspection; no archive
binary was added to this repository or tracker.
The images identify as 32-bit ARM ABL and 64-bit AArch64 XBL ELF executables.
Their SHA-256 digests are `d334e6db277af075f734aaab23f9c3783c633fca233468fe2999a0a414f5f4ce`
and `cc713cfd89c7a45ced3aec8450feefd98355f4f4ab583357d3bbf72c147210ea`,
respectively.

The archive's `boot.img` has SHA-256
`97c67fa5f0e0a01de4a85d5d9b598077be119cf5de6815a7e742074d6760b14e`. Its
ramdisk identifies model `YNDX-000SB`, device `Amber`, and build fingerprint
`Yandex/Amber/Amber:9/8710.2.A.0037.20201023/10232034:user/release-keys`.
The gzip kernel reports `Linux version 4.4.153-perf+` and build time
`Fri Oct 23 21:43:46 CST 2020`. Its embedded `IKCONFIG` archive has SHA-256
`17631c0cbf653f1e0119bbb2e6065f70627cdd30d3fa2338f52cbe86601566f5` and
sets `CONFIG_ARCH_SDM630=y`, `CONFIG_NR_CPUS=8`, and
`CONFIG_LOCALVERSION="-perf"`; `CONFIG_MACH_YANDEX_AMBER` is unset. This
confirms the package is for Amber and provides an older SDM630 kernel/config
reference, but it does not match the active July image. The active OTA kernel
reports `4.4.206-Amber@aosp+` and its embedded config sets
`CONFIG_MACH_YANDEX_AMBER=y`. Neither binary identifies the exact source
revision used for the active build.

The archive's boot image is an Android header-v1 image with `page_size=4096`.
Its header requests kernel `0x80008000`, ramdisk `0x81000000`, second stage
`0x80f00000`, and tags `0x80000100` when the `Kernel` region base
`0x80000000` is added to the stored offsets (`kernel_addr=0x8000`,
`ramdisk_addr=0x01000000`, `tags_addr=0x100`). All four lie inside the
configured `Kernel` region `0x80000000`–`0x85800000`. The `kernel_size` field
is `47,073,841` bytes, but that span is an `Image.gz-dtb` container: the first
`11,545,966` bytes are one gzip member (uncompressed `35,667,976` bytes, arm64
Image `text_offset=0x80000`, `image_size=0x2589000`), followed by
`35,527,875` bytes holding 111 concatenated FDTs, each beginning with the
`d00dfeed` magic. The appended DTBs include the live root identity
`Qualcomm Technologies, Inc. SDM 630 PM660 + PM660L MTP` /
`qcom,sdm630-mtp` (for example the `300,460`-byte entry `dtb027`, board-id
`0x08 0x00`, msm-id `0x13e 0x00`). None of the 111 contains `Amber`, `YNDX`,
or `yphone`, but eight carry the Yandex battery profile
`qcom,3477937_arima_yandexvek_3060mah_...`. The live root's
`qcom,msm-id`/`qcom,board-id`/`qcom,pmic-id` triple is the selector the
bootloader uses; stock `dtb027` matches msm-id and board-id but lists a third
PMIC group that the live DTB does not, so the active July build's table
differs. This shows how the Android DTB reaches the kernel without a separate
`dtbo` partition and why `dtb_idx` is empty, but it does not identify which
exact entry the active bootloader selected or how it fixed it up.

The compressed kernel ends at `0x80b0ad6e`, so the header ramdisk address
`0x81000000` does not overlap the compressed stream. The header's
`kernel_addr`/`ramdisk_addr`/`tags_addr` are not the runtime layout, however.
A closely related public Qualcomm EDK2
[`BootLinux.c`](https://github.com/SHIFTPHONES/android_bootable_bootloader_edk2/blob/sos-3.x/QcomModulePkg/Library/BootLib/BootLinux.c)
(whose debug strings `Memory Base Address`, `Kernel Load Address`,
`Ramdisk Load Address`, and `Device Tree Load Address` are present in the
extracted binary) never reads those header fields. It takes `BaseMemory` from
the RAM partition table, computes
`KernelLoadAddr = BaseMemory | PcdGet32(KernelLoadAddress)`, sets
`KernelEndAddr = BaseMemory + PcdGet32(RamdiskEndAddress)`, and places the
ramdisk and DTB downward from that end:
`RamdiskLoadAddr = KernelEndAddr - (round_to_page(RamdiskSize) + PageSize)`
and `DeviceTreeLoadAddr = RamdiskLoadAddr - (2 MiB + PageSize)`. The arm64
Image's `text_offset=0x80000` and the public `KERNEL_64BIT_LOAD_OFFSET=0x80000`
are consistent with `PcdGet32(KernelLoadAddress)=0x80000`, i.e.
`KernelLoadAddr=0x80080000` when `BaseMemory=0x80000000`, and the active
pstore log reports a comparable decompressed footprint
(`17,918K` code, `2,898K` rwdata, `8,116K` rodata, `8,192K` init, `5,592K`
bss). The exact PCD values and the runtime RAM-partition table are not
captured, so treat the header values as legacy hints and the computed layout
as a sourced inference, not an observed runtime map.

Both ELFs contain a structurally bounded, checksum-valid UEFI firmware volume:
the ABL volume starts at file offset `0x3000` and has length `0x22000`; the
XBL volume starts at `0x7e6c0` and has length `0x1b5800`. XBL strings include
UEFI-core startup messages and Qualcomm `Sdm660Pkg` build paths. This makes
the package's XBL the first identified local source for the stock UEFI code.
It does not establish the runtime load address, available services, or a
UniXNU-compatible Mu-Silicium firmware volume. No XBL/ABL image was flashed or
manually booted.

A read-only disassembly of the supplied XBL ELF (`llvm-objdump -d
--no-show-raw-insn`, SHA-256 above) found no CPUECTLR_EL1
(`S3_1_C15_C2_1`) or EL3 alias (`S3_6_C15_C2_1`) transfer, and no ACTLR_EL2
or ACTLR_EL3 access, in its executable load segments. It did contain a
sequence at virtual address `0x1469c140` that clears ACTLR_EL1 and several
other EL1 registers. This binary inspection gives no direct evidence that
XBL sets Cortex-A53 SMPEN or permits a later EL1 write. It cannot rule out
setup by earlier secure firmware, ROM, or another component absent from this
archive, and it does not reveal the live register state at OS handoff.

XBL's embedded `[MemoryMap]` configuration contains these 14 DDR records:

| Label | Base | Length | HOB action | Resource / attribute | EFI type | Cache attribute |
| --- | ---: | ---: | --- | --- | --- | --- |
| Kernel | `0x80000000` | `0x05800000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `Reserv` | `WRITE_BACK_XN` |
| SMEM | `0x86000000` | `0x00200000` | `AddMem` | `MEM_RES / UNCACHEABLE` | `Reserv` | `UNCACHED_UNBUFFERED_XN` |
| DXE Heap | `0x94000000` | `0x09400000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `Conv` | `WRITE_BACK_XN` |
| Display Reserved | `0x9d400000` | `0x02400000` | `AddMem` | `MEM_RES / WRITE_THROUGH` | `LdData` | `WRITE_THROUGH_XN` |
| FV Region | `0x9f800000` | `0x00200000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `BsData` | `WRITE_BACK_XN` |
| ABOOT FV | `0x9fa00000` | `0x00200000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `Reserv` | `WRITE_BACK_XN` |
| UEFI FD | `0x9fc00000` | `0x00300000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `BsData` | `WRITE_BACK` |
| SEC Heap | `0x9ff00000` | `0x0008c000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `BsData` | `WRITE_BACK_XN` |
| CPU Vectors | `0x9ff8c000` | `0x00001000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `BsData` | `WRITE_BACK` |
| MMU PageTables | `0x9ff8d000` | `0x00003000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `BsData` | `WRITE_BACK_XN` |
| UEFI Stack | `0x9ff90000` | `0x00040000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `BsData` | `WRITE_BACK_XN` |
| DBI Dump | `0x9ffd0000` | `0x00027000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `RtData` | `WRITE_BACK_XN` |
| Log Buffer | `0x9fff7000` | `0x00008000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `RtData` | `WRITE_BACK_XN` |
| Info Blk | `0x9ffff000` | `0x00001000` | `AddMem` | `SYS_MEM / SYS_MEM_CAP` | `RtData` | `WRITE_BACK_XN` |

These records were parsed from `uefiplat.cfg`, the config file embedded in the
XBL UEFI firmware volume; the same text appears in the active `xbl_b` image at
offset `0xa5852`. The `MemoryType` column's post-handoff meaning is summarized
in the UEFI-structure subsection below. The configured display span is
`MEM_RES`, and the later firmware allocations have their own EFI memory types.
They describe the XBL build's configured HOB input, not the live HOB or UEFI
`GetMemoryMap()` result. The XBL also contains `RamPartitionTableLib.c` and
messages for a missing memory-map configuration or unreadable RAM partition
table. This shows that the image contains those code paths, not which branch
ran on this boot. The separate table may affect the runtime map. A TianoCore
[Qualcomm UEFI reference](https://github.com/tianocore/edk2-platforms/blob/master/Platform/Qualcomm/QualcommMinPlatformPkg/README.md)
describes XBL providing a RAM partition table through SMEM for UEFI map/HOB
construction; that is Qualcomm architecture context, not proof of Amber's
runtime table contents. Thus the parsed rows are a detailed static input, not
the full live memory map.

### ABL and XBL UEFI structure (host-only analysis, 2026-12-07)

The active `abl_b` partition (1,048,576 bytes, SHA-256
`ceb131b0a1a192ef90f640fbd8594f3b35a5d4111e429ec2d1ab9d72aff7b6c1`) is a
signed 32-bit ARM ELF with entry `0x9fa00000`. Only `0x25000` bytes are
non-zero; the rest of the partition is zero. Its loadable code segment is a
UEFI firmware volume (filesystem GUID
`8c8ce578-8a3d-4f1c-9935-896185c32dd3`, length `0x22000`, header checksum
`0xd3be`) holding one `EFI_FV_FILETYPE_FIRMWARE_VOLUME_IMAGE` file
(`9e21fd93-9c72-4c15-8c4b-e77f1db2d792`). That file's GUID-defined section
uses the EDK2 LZMA GUID `ee4e5898-3914-4259-9d6e-dc7bd79403cf`; the stream at
FV offset `0x78` is a standard LZMA-alone stream (properties `0x5d`, 16 MiB
dictionary, `364,744` bytes out). The decompressed bytes contain an
`0x590c0`-byte inner firmware volume containing a single `LinuxLoader`
application (`59d536f5-9f45-4fa8-8bbc-43b554ecae8d`, type `0x09`) plus a pad
file. Its PE32 section is AArch64 (`machine 0xaa64`) and `364,548` bytes,
SHA-256 `e2907cdeb8a7100793be441622608818dab706cc9933aa34c8ad517d9731d616`.
The embedded build path is
`.../8710_official_build/android/out/target/product/yphone/obj/ABL_OBJ/Build/DEBUG_CLANG35/AARCH64/QcomModulePkg/Application/LinuxLoader/...`,
so this is a debug Qualcomm EDK2 build for product `yphone`.

The LinuxLoader imports the standard UEFI boot services: its
`ShutdownUefiBootServices` routine calls the table entry at offset `0x38`
(`GetMemoryMap`) and the entry at offset `0xe8` (`ExitBootServices`), and
prints `Shutting Down UEFI Boot Services`. It also asserts on a non-null HOB
list (`mHobList`, `HobStart`) and prints `Memory Base Address`, `Kernel Load
Address`, `Ramdisk Load Address`, and `Device Tree Load Address`. It locates an
`EFI_RAMPARTITION_PROTOCOL` and warns when the SMEM RAM partition table is
missing. These are code and string observations, not a captured map.

A read-only disassembly of this exact `LinuxLoader` PE confirms those address
logs are connected to value-bearing call sites: the `Memory Base Address`
format is referenced by the `add` at PE RVA `0x9590`, while `Kernel Load
Address`, `Ramdisk Load Address`, and `Device Tree Load Address` are referenced
by the `add` instructions at `0xae94`, `0xaf2c`, and `0xafc8`. The embedded
build strings identify
`Oct 23 2020 20:57:16`. The PE is stripped, so these call sites confirm the
loader carries and reports the computed values, but do not recover the
compiled PCD values or prove which conditional placement path ran. The
nearby public EDK2 source remains a comparison, not a substitute for the
missing exact build inputs or the runtime RAM-partition table.

The active `xbl_b` partition (3,670,016 bytes, SHA-256
`9b45fc55dd535442b7b403da58f2941a2da14ad53c8954695a389db121f66890`) is a
64-bit AArch64 ELF. Its program header at virtual `0x9fc00000` maps file offset
`0x7e6c0` for `0x1b5800` bytes; that region is a UEFI firmware volume
(SHA-256 `e9de1a612920c3c074c741a83eee18878c7c9e694ef27f6d1ca2d383d91d3cb0`)
containing a `DXE_CORE` file (type `0x03`) and a `uefiplat.cfg` driver file.
This is the XBL row named `UEFI FD`, so the static configuration and the
embedded volume agree.

`uefiplat.cfg` (7,342 bytes, SHA-256
`4c74537e7e92f65c401afdc79168247b8ec9ace77f4c45db51177abfb6cdc6aa`)
contains the same 14-row `[MemoryMap]` already tabulated above, byte-identical
to the text at `xbl_b` offset `0xa5852`, plus a `[RegisterMap]` and
`[ConfigParameters]` section. The register map includes `APCS_GIC500_GICD` at
`0x17a00000` (`0x10000`), `APCS_GIC500_GICR` at `0x17b00000` (`0x100000`),
`QTIMER` at `0x17900000` (`0x30000`), `APCS_CC` at `0x17800000` (`0x100000`),
`IMEM Base` at `0x14680000` (`0x40000`), and the `SMEM` DDR region at
`0x86000000` (`0x200000`). These agree with the live FDT, the minimal ADT
prototype's GICD/GICR tuples, and the GIC geometry already recorded.

The public Qualcomm
[`Sdm660Pkg/LA/uefiplat.cfg`](https://github.com/David112x/android-firmware-qti-sdm660/blob/b5e5bb9ed6c92442fd502b3e726d7c8024dc0763/boot_images/QcomPkg/Sdm660Pkg/LA/uefiplat.cfg)
at repository commit `b5e5bb9ed6c92442fd502b3e726d7c8024dc0763` has the same
SHA-256 (`4c74537e7e92f65c401afdc79168247b8ec9ace77f4c45db51177abfb6cdc6aa`)
as the file extracted from active `xbl_b`. This pins the exact configuration
text to a public Qualcomm source snapshot, but not the complete active XBL
build: the public source identifies a later `BOOT.XF.1.4-00280` build family,
while Amber's embedded build label is `BOOT.XF.1.4-00270-S660LZB-2`.

The same source snapshot's
[`RamPartitionTableLib.c`](https://github.com/David112x/android-firmware-qti-sdm660/blob/b5e5bb9ed6c92442fd502b3e726d7c8024dc0763/boot_images/QcomPkg/Library/RamPartitionTableLib/RamPartitionTableLib.c)
shows the dynamic side of the map: it reads
`SMEM_USABLE_RAM_PARTITION_TABLE`, filters entries to system-memory SDRAM,
uses `available_length` for version 2 (or `length` for version 1), and records
those ranges as `EfiConventionalMemory`. The version 1 path also trims 2 MiB
when a region ends exactly at 4 GiB. This makes additional conventional DDR
ranges beyond the 14 static config rows an expected source-code path. The
active XBL contains the matching RAM-partition-table strings and the static
config, but neither the active SMEM table nor the runtime HOB/UEFI map has been
captured; the public implementation is corroborating source, not a byte-for-
byte match for the active firmware.

The `[MemoryMap]` `MemoryType` column is the configured post-handoff intent:
`Conv` for `DXE Heap` (conventional/free), `BsData` for `FV Region`,
`UEFI FD`, `SEC Heap`, `CPU Vectors`, `MMU PageTables`, and `UEFI Stack`
(freed at `ExitBootServices`), `Reserv` for `Kernel`, `SMEM`, and `ABOOT FV`
(not handed to the OS), `LdData` for `Display Reserved`, and `RtData` for
`DBI Dump`, `Log Buffer`, and `Info Blk` (runtime-preserved). This is the
configured pre-handoff ownership. It does not include the runtime DXE
allocations, the SMEM RAM partition table's final effect, or the actual
`GetMemoryMap()` output.

Cross-checking the live `/reserved-memory` nodes against `uefiplat.cfg` shows
which reservations are firmware-configured and which are later DTB carve-outs.
The `wlan_msa_guard`/`wlan_msa_mem` nodes (`0x85600000`/`0x85700000`) lie
inside the configured 88 MiB `Kernel` region; `pil_mba_region`
(`0x94800000`), `buffer_region` (`0x94a00000`), and the last 8 MiB of
`adsp_fw_region` (`0x92a00000`/`0x01e00000`) overlap the first 8 MiB of the
configured `DXE Heap`; `splash_region` (`0x9d400000`/`0x02300000`) and
`dfps_data_mem` (`0x9f7ff000`) lie inside the configured `Display Reserved`.
The `removed_region0` (`0x85800000`/`0x03700000`), `modem_fw_region`
(`0x8ac00000`/`0x07e00000`), and `ramoops_region` (`0xb0000000`/`0x00400000`)
are not in the config; they are later DTB reservations in otherwise
conventional DDR. The reusable pools (`adsp_region`, `qseecom_region`,
`secure_region`, `linux,cma`, `venus_fw_region`) are allocated at boot and
appear at the pstore addresses already recorded. In particular, the pstore log
places `venus_fw_region` at `0x9f800000` (8 MiB), exactly the configured
`FV Region`/`ABOOT FV`/`UEFI FD` span `0x9f800000`–`0xa0000000`, so those
firmware regions are reclaimed by Linux after handoff and are not carried into
the DTB `/reserved-memory`. This supports the interpretation that
`uefiplat.cfg` is the firmware-owned/special-region baseline and the live DTB
adds the OS-level carve-outs; it does not by itself prove the runtime
`GetMemoryMap()` descriptor list.

Two configuration details need caution. `[ConfigParameters]` sets
`PlatConfigFileName = "uefiplatLA.cfg"` and `OsTypeString = "LA"`, but no
separate `uefiplatLA.cfg` was found in `abl_b`, `xbl_b`, or the empty `LOGFS`
volume; the embedded `uefiplat.cfg` is the available copy. A search of all 18
members of the stock package found the `uefiplatLA.cfg` string only in
`xbl.img`, and that image contains exactly one `[MemoryMap]`. The active
`xbl_b` is exactly the stock `xbl.img` followed by `1,101,824` zero bytes to
the `3,670,016`-byte partition (likewise `abl_b` is the stock `abl.img` plus
`897,024` zero bytes), so both embed the same `7,323`-byte config text
(SHA-256 `07aa4a7b0eeb9091b5a23844b6e717ec7d0c3fb7b7a8fe5fa05622e315fd31d5`).
The configured map is therefore the stock package's map, and no override file
was present in the package. It also sets
`EnableShell = 0x1`, `DefaultBDSBootApp = "LinuxLoader"`, `NumCpus = 4`,
`NumActiveCores = 8`, `TzAppsRegnAddr = 0x86d00000` (`0x2200000`),
`DBIDumpDDRBase = 0x9ffd0000`, and `SecurityFlag = 0xc4`. The `DXE Heap`
`0x94000000 + 0x09400000` ends at `0x9d800000`, overlapping the `Display
Reserved` start `0x9d400000` by 4 MiB; the live FDT's shorter splash span is
consistent with a later carve, but the overlap is not resolved. None of these
values has been promoted to an Amber board setting.

The `UEFI FD` row is now corroborated by the embedded `0x9fc00000` firmware
volume described above, but the row is still the configured load region, not a
captured live UEFI memory map or verified firmware HOB. It remains a candidate
board input, not an Amber board setting. Android reports 3,830,440 kB total
memory and 163,840 kB CMA, but those totals do not independently confirm the
listed physical ranges.

The matching stored Android FDT fills XBL's 36 MiB display span with a
`0x023ff000` splash node and a final 4 KiB DFPS page. The live FDT keeps the
DFPS page but shortens splash to `0x02300000`, leaving `0x000ff000` between
them. Android's `/proc/iomem` classifies that interval as System RAM after
handoff. Together these readings show a post-XBL difference: the stock XBL
configuration intends the full 36 MiB to be reserved, while the live Linux
description exposes nearly 1 MiB less as reserved. The active ABL's
`UpdateSplashMemInfo` routine is now identified as a pre-kernel fixup capable
of shortening the splash `reg` using `DisplaySplashBufferInfo`; whether it
succeeded during this boot and whether the live UEFI HOB followed the static
XBL configuration remain unverified. Do not use the XBL strings as final
UniXNU memory constants.

The public Yandex `lineage-17.1` SDM630 base DTS defines `splash_region` at
`0x9d400000` with size `0x023ff000`, followed by a 4 KiB `dfps_data_mem` at
`0x9f7ff000`. Together they span exactly `0x02400000`, matching the XBL
`Display Reserved` length. The live properties on this phone instead report
`splash_region` size `0x02300000` and the same 4 KiB DFPS block, leaving an
unlabeled `0x000ff000` gap.

Two public Qualcomm source snapshots show different reservation layouts. The
[Google kernel `sdm630.dtsi` change](https://android.googlesource.com/kernel/msm.git/%2B/e38998faf70429357419a02f5850ceefe9e887b6%5E1..e38998faf70429357419a02f5850ceefe9e887b6/)
changed a 36 MiB splash region to `0x023ff000` plus the final 4 KiB DFPS page;
the public Yandex DTS uses that latter layout. A separate
[AOSP SDM660 common DTS snapshot](https://android.googlesource.com/kernel/msm-extra/devicetree/%2B/refs/tags/android-s-v2-beta-1_r0.5/qcom/sdm660.dtsi#439)
defines a `0x02300000` splash region and a 1 MiB DFPS region at
`0x9f700000`. The live tree combines the 35 MiB splash size from that SDM660
snapshot with the final-page DFPS address from the newer SDM630 layout. This
is consistent with differing source layering, source revision, or an overlay,
but it does not identify which produced the loaded tree. The live compatible
tuple (`qcom,sdm630-mtp`, `qcom,sdm630`, `qcom,mtp`) identifies the MTP tree
family only. The `0x000ff000` gap remains unlabeled and must not be treated as
free memory or assigned to firmware without further evidence.

The ABL and XBL images contain `YandexPhone1` and `YANDEX LLC` identity strings,
and XBL includes the build label `BOOT.XF.1.4-00270-S660LZB-2` under an `8710`
official-build path. The connected phone's earlier fastboot query reported
bootloader version `8710-01`, which is a broad family/version match. These
strings were not cryptographically validated. The active-slot hash comparison
below independently confirms the supplied XBL image matches `xbl_b`.

That slot comparison was later performed without downloading the partition.
The active slot was `b`; ADB's `Rooted debugging` option was temporarily
enabled, and the read-only SHA-256 of `/dev/block/by-name/xbl_b` was
`9b45fc55dd535442b7b403da58f2941a2da14ad53c8954695a389db121f66890`. The
partition size was 3,670,016 bytes. Its first 2,568,192 bytes hashed to the
same value as the package's `xbl.img`, and the full partition hash matched the
package image followed by 1,101,824 zero bytes. This confirms that active
`xbl_b` contains the exact supplied `xbl.img` with zero padding to partition
size. Slot `xbl_a` was not checked. Rooted debugging was switched off after
the hash; `adb unroot` reported that `adbd` was already non-root, and
the later `adb shell id` confirmed UID 2000. Rooted debugging was also
switched off after reading the device-tree properties. No partition was
written, and no partition or device-tree binary was copied to the host.

The archive also contains a 53,604,352-byte `boot.img`. Its Android header
reports version 1, 4096-byte pages, a kernel size of `0x2ce4a31`, and a
ramdisk size of `0x637b8e`; the second-stage image size is zero. Its SHA-256
digest is `97c67fa5f0e0a01de4a85d5d9b598077be119cf5de6815a7e742074d6760b14e`.
Its header also gives `kernel_addr=0x8000`, `ramdisk_addr=0x01000000`,
`second_addr=0x00f00000`, and `tags_addr=0x00000100`. These are small offsets,
not standalone physical addresses; adding the XBL `Kernel` base `0x80000000`
places the kernel at `0x80008000`, the ramdisk at `0x81000000`, and the tags at
`0x80000100`. That base is an inference from the XBL map, not a field in the
header.
The command line identifies a Qualcomm Android boot and a `user` build
variant. These are stock-package packaging clues, not a confirmed description
of the handset's currently installed boot image or the settings required by
an Amber UniXNU image. The kernel and ramdisk were not separately extracted.

A bounded scan of this stock `boot.img` found five valid flattened-device-tree
candidates with compatible `qcom,sdm630-mtp`, `qcom,sdm630`, `qcom,mtp`. The
candidate whose model string exactly matches the live phone's model is
`Qualcomm Technologies, Inc. SDM 630 PM660 + PM660L MTP`. All five candidates
report `splash_region` at `0x9d400000/0x023ff000` and `dfps_data_mem` at
`0x9f7ff000/0x1000`. This agrees with the public Yandex base DTS and XBL's
36 MiB display reservation, but differs from the live tree's
`0x02300000` splash range. The stock boot image is not the active Android 10
boot image, so its matching model and reservation values do not identify the
exact tree currently loaded by the phone. Candidate blobs were parsed in
memory; no device-tree file was retained in the repository or tracker.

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

The live Linux boot arguments select the HX83112A Truly 1080p video panel
configuration, and the live device tree reports the Himax touchscreen on I²C
address `0x48`. This narrows the active software configuration, but the
physical panel and Himax assembly variants remain unverified. The Wi-Fi combo
chip also remains unknown. Rooted debugging was temporarily enabled for
read-only XBL and device-tree inspection, then turned off; the raw tree and
decompiled text were deleted after extracting the needed fields.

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
- What verified-boot constraints apply at each stage? The chain is XBL ->
  embedded UEFI DXE -> `LinuxLoader`, and `uefiplat.cfg` sets
  `SecurityFlag = 0xc4`; fastboot reports `unlocked: yes` and `secure: yes`.
  The runtime effect of those flags is not established.
- What are the runtime DXE allocations and the SMEM RAM partition table's
  final effect on the pre-handoff map? `uefiplat.cfg` gives the configured
  map, but not the live `GetMemoryMap()` result.
- What are the exact `KernelLoadAddress`/`RamdiskEndAddress` PCD values and
  the runtime RAM-partition table that `LinuxLoader` uses to place the kernel,
  ramdisk, and DTB? The public `BootLinux.c` algorithm and the binary's debug
  strings agree, but the PCD values and the actual table are not captured; a
  UART capture or a memory-map probe is needed.
- Which boot firmware partition on the connected handset matches the local
  stock package? Active `xbl_b` matches `xbl.img` from the package, including
  zero padding to partition size. The inactive `xbl_a` slot was not checked.
- Can an Amber-specific image be temporarily booted without changing persistent
  partitions? No Amber image exists yet, and temporary boot has not been tried.
- Is any existing UniXNU kernel or userspace build compatible with Amber? This
  has not been demonstrated.
