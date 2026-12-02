# Amber porting feasibility

Research snapshot: 2026-12-02. This is a source review, not a build or device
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
contains SDM660 references such as the Xiaomi Mi Pad 4 (`clover`); it contains
no Amber or SDM630 entry at the time of this review. The Clover source in
`references/clover/` is therefore a nearby platform-family reference, not a
ready Amber board port. Its board file, device tree, drivers, firmware choices,
and results must not be copied as Amber facts.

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
| CPU layout | Eight Cortex-A53 cores on Amber | SDM660 reference has a different big/little core configuration | Do not reuse the CPU map or performance assumptions. |

Amber GIC, timer, and storage values above come from the live FDT; the decoded
values are recorded in the [device inspection note](./amber-device.md). Sources:
[Yandex SDM630 DTS](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/sdm630.dtsi),
[Clover SDM660 DTS reference](../references/clover/notes/sources/sdm660/sdm660.dtsi),
and [UniXNU-Lavender's pinned board facts](https://github.com/Chromitsune/UniXNU-Lavender).

Inference: matching GIC and timer values make limited platform-code reuse
plausible. They do not prove that the complete SDM660 profile, PMIC wiring,
memory map, storage controller setup, GPU, or firmware path can be reused.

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
`4.4.206-Amber@aosp+`. The public Yandex kernel `lineage-17.1` branch currently
ends at commit
[`612b7ce2`](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/tree/612b7ce2c1039b9a099a417e33fa6a4e6ac44dca),
dated 2020-04-06. At that commit the kernel Makefile says 4.4.205 and the
Amber defconfig sets `CONFIG_LOCALVERSION="-lineageos"`. The installed build
is one stable patch version newer and has the different suffix
`-Amber@aosp+`; the public branch tip therefore is not an exact match for the
installed kernel. It remains the closest identified public board-specific
source. A derivative, private source tree, or local build change is possible,
but no exact source commit has been established.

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
`/dev/block/mmcblk0p13`, but an unprivileged 4096-byte header read is denied.
`ro.boot.dtb_idx` and `ro.boot.dtbo_idx` are empty; that does not prove there
was no bootloader FDT edit or overlay. `dmesg` access is also denied to the
normal shell. The phone's system setting currently disables `adb root`, so
the active boot partition cannot be hashed through the available ADB shell.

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
unique matching model make this OTA the strongest identified source for the
running Android build. They do not prove the bytes currently stored in
`boot_b` or the FDT selected at boot, because that partition could not be
read.

The live FDT still reports splash `0x9d400000/0x02300000` and DFPS
`0x9f7ff000/0x1000`. Compared with the matching OTA tree, the live tree reduces
the splash node by `0x000ff000`, leaving the interval
`0x9f700000–0x9f7fefff` unnamed by these two nodes. The OTA image explains
the source-tree/XBL 36 MiB split, but not the live FDT change. A bootloader
fixup, a different active boot image, or another FDT transformation remains
possible; no current evidence distinguishes them. The 1 MiB interval must
remain unassigned until the active FDT source and runtime firmware memory map
are established. The unprivileged by-name listing exposes no `dtbo` entry,
which narrows but does not conclusively rule out an overlay path.

UniXNU's documented device flow still builds a device-specific Mu-Silicium
firmware volume and packages it with BootShim, a firmware device tree and a
payload ramdisk in an Android boot image. That flow needs verified board
values for the runtime firmware base and size, boot-image header settings and
memory reservations, as well as firmware services for display, input and
payload storage. The supplied stock package contains an XBL ELF with a
checksum-valid UEFI firmware volume. A read-only hash comparison confirms the
active phone slot `xbl_b` is exactly the package's `xbl.img` plus zero padding
to the partition size; inactive `xbl_a` was not checked. The package's stock
`boot.img` uses Android boot header version 1 and 4096-byte pages. That is a
packaging reference, not confirmation of the handset's current Android image
or the required settings for a custom image. The package does not provide an
Amber-specific Mu-Silicium volume or prove which stock firmware services can
be reused.

A bounded scan of that stock `boot.img` found five valid compiled device-tree
candidates for the SDM630 MTP family. One candidate's model string matches the
live phone's model exactly; all five give splash `0x9d400000/0x023ff000` and
DFPS `0x9f7ff000/0x1000`. This confirms the stock package's MTP display-memory
layout and agrees with the Yandex base DTS and XBL reservation. It does not
identify the tree loaded by the current Android 10 system, and the candidates
were parsed in memory rather than saved as vendor files.

XBL's embedded configuration strings list candidate regions including a
3 MiB `UEFI FD` at `0x9fc00000`, a 148 MiB DXE heap at `0x94000000`, a kernel
reservation at `0x80000000` of length `0x05800000`, and a 36 MiB display
reservation at `0x9d400000`. The live device tree reports RAM banks
`0x80000000/0x80000000` and `0x100000000/0x7e4c0000` (base/size). Its WLAN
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
the exact loaded input is unknown. The matching-model DTB candidate in the
user-provided stock `boot.img` has the Yandex base-DTS layout, so that stock
image alone does not explain the live difference. The `0x000ff000` gap has no
named reserved-memory node, and must not be treated as free or firmware
memory.

The kernel exposes `/sys/firmware/fdt` but no `/sys/firmware/efi` memory-map
directory, so no runtime UEFI memory map/HOB was available to compare.
Android reports 3,830,440 kB total memory and 163,840 kB CMA. Keep XBL values
as candidates until the runtime UEFI memory map and exact reservation ownership
are established; do not use them as final board constants. See the
[Yandex SDM630 base DTS](https://github.com/DevelopedInside/android_kernel_yandex_sdm660/blob/lineage-17.1/arch/arm/boot/dts/qcom/sdm630.dtsi#L408-L415).
The package also contains `YandexPhone1` identity strings and an `8710` build
path, broadly consistent with the phone's earlier fastboot version `8710-01`.
See the official
[UEFI firmware integration guide](https://unixnu.com/porting/uefi-firmware)
and [bring-up stages](https://unixnu.com/porting/bring-up).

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
Amber-specific firmware port. The correct next milestone is a host-built Amber
boot image with sourced inputs, followed by a temporary boot test. Nothing has
yet been booted through `fastboot boot` on this device.

## Current conclusion

| Question | Finding |
| --- | --- |
| Is there an Amber-specific UniXNU port? | None found in the current UniXNU device registry. |
| Is there a documented SDM630 UniXNU profile or Amber firmware bundle in the checked indexes? | No. The current UniXNU registry has no SDM630 entry, the Project-Silicium Device-Binaries index has no Amber directory, and the Renegade Project device list has no SDM630 device; independent work may exist elsewhere. |
| Is there a nearby EDK2 source to compare? | Yes. edk2-porting/edk2-msm has SDM660 shared configuration plus Clover and Wayne board configs. It is comparison material only until SDM630 compatibility and Amber firmware inputs are verified. |
| What does the live phone report for its SoC? | `soc_id=318`, `machine=SDM630`; the CPU hardware string also says SDM630. |
| What panel/touch source is selected for Amber Android? | The live boot arguments select HX83112A Truly 1080p video configuration; the physical panel and Himax assembly variants remain unconfirmed. |
| Which bootloader partitions are exposed by name? | `xbl_a`/`xbl_b` and `abl_a`/`abl_b`; no standalone `uefi` label. Active `xbl_b` matches the package image plus zero padding; `xbl_a` was not checked. |
| Can ADB read those partitions as root? | Rooted debugging was temporarily enabled for read-only XBL hashing and selected memory properties, then turned off. The normal shell is UID 2000. |
| Can the current unprivileged shell inspect the active boot image? | No. `boot_b` links to `/dev/block/mmcblk0p13`, but reading its first 4096 bytes returns `Permission denied`. |
| Can fastboot fetch the active XBL for comparison? | No. With slot `b` active, `fastboot fetch xbl_b` returned `Device does not support fetch command`; no partition data transferred. |
| What does fastboot report? | Product `Yandex_Phone`; `kernel: uefi`; `unlocked: yes`, `secure: yes`; A/B slots with B active; both boot partitions are 64 MiB. The kernel variable alone does not prove a custom UEFI or UniXNU boot path. |
| Does the `kernel: uefi` variable mean UniXNU can boot now? | No. An Amber Mu-Silicium firmware volume, matching BootShim and boot-image inputs, board device tree and payload path remain unbuilt. |
| Is the SDM660 reference directly reusable? | Unknown. The Android BSP shares an `sdm660` label, but Amber's device sources identify Snapdragon 630. Hardware compatibility has not been established. |
| Is an Amber `board.toml` ready to write? | No. The matching shared SoC source and board-level inputs have not been verified. |
| Has UniXNU booted on Amber? | No. No Amber image exists yet, and `fastboot boot` has not been tried. |
| Is the handset currently available over ADB? | Yes. The live tree reports `qcom,sdm630-mtp`, `qcom,sdm630`, and `qcom,mtp`; rooted debugging is off and the shell is back to UID 2000. |

## Open porting checklist

| Item | Status | Next concrete step |
| --- | --- | --- |
| Exact active Android DTB/DTBO source | Strong OTA candidate identified: matching release package, exact running kernel version/build time/config, and one exact-model FDT. Direct `boot_b` hash remains unverified because `adb root` is disabled by the phone's system setting; `dtb_idx`/`dtbo_idx` are empty. | If device-owner settings later make a read-only partition check available, hash active `boot_b`; otherwise retain the OTA as a high-confidence source candidate and the exact installed bytes as unknown. |
| Ownership of the `0x000ff000` display gap | Open. Matching OTA DTB and XBL reserve the 36 MiB display span as splash `0x23ff000` plus final-page DFPS; the live FDT shrinks splash to `0x2300000`, leaving the preceding `0xff000` unnamed. | Identify what transforms or replaces the OTA FDT and capture the runtime UEFI memory map/HOB before assigning the interval. |
| Runtime UEFI memory map/HOB | Not available through the current Android shell; `/sys/firmware/efi` was absent and `dmesg` is permission-restricted. | Determine whether the stock UEFI exposes `GetMemoryMap` to a small diagnostic EFI application or UniXNU loader; review the temporary-boot path and its risk before using it. |
| Exact running kernel source revision | Binary identity is now verified against the matching OTA: 4.4.206, `-Amber@aosp+`, 2020-07-23 build time, and Amber/SDM630 config. Closest public board-specific source remains Yandex `lineage-17.1` commit `612b7ce2` (4.4.205, `-lineageos`); exact source commit is still unknown. | Locate a verifiable source archive or build manifest for this exact package; until then treat the public branch as the closest reference, not its exact source. |
| SDM630 shared SoC layer | Not found. Checked EDK2 source has SDM660 but no SDM630 package; only individually matching GIC, timer, and SDHCI facts support limited reuse. | Define a new SDM630 layer from pinned primary sources, or establish a compatible upstream package before selecting reusable code. |
| Amber board configuration and image | Not started; UEFI FD runtime address/size, full memory ownership, and boot-image settings are not verified. | Fill sourced fields only after resolving the map and active boot inputs; then host-build and inspect the image before any device boot experiment. |
| UniXNU boot stages on Amber | Not tested. No Amber image has been booted. | Prepare a reviewed, non-persistent boot plan after a valid board image exists; record stage logs before updating tracker statuses. |

Raw vendor firmware and full device-tree dumps remain outside Git and the
tracker. Keep observations, hypotheses and unknowns separate in every new
entry.

UniXNU's [device repository guide](https://unixnu.com/porting/device-repository)
requires a board configuration, device tree, source pins, and a complete
porting record before a repository is considered a buildable device port.
