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
| CPU hardware string | `Qualcomm Technologies, Inc SDM630` |
| CPU cores | 8 × Cortex-A53, ARMv8-A |
| Android | Android 10, LineageOS 17.1-based build |
| Partition layout | A/B boot, system, and vendor entries are present in by-name listing |
| AVB state | `orange` |
| Bootloader lock | Unknown; inspected properties did not establish the lock state |

The reported `sdm660` platform and `SDM630` CPU string are both retained as
observations; they have not been reconciled into a board-level SoC identity.
The AVB color alone does not establish whether the bootloader is unlocked.

## Public hardware references

The public [LineageOS Amber device tree](https://github.com/LineageOS/android_device_yandex_Amber)
and [LineageOS device page](https://wiki.lineageos.org/devices/Amber/install/)
are useful sources for the device's Android support. Public tree data describes
the Qualcomm platform family and references the `qcwcn` Wi-Fi and `cherokee`
Bluetooth stacks. Those labels do not identify the exact radio parts.

Published device specifications list a Snapdragon 630, 4 GB LPDDR4, 64 GB eMMC,
Adreno 508, a 5.65-inch 1080 × 2160 IPS display, and a Qualcomm WCD9340 audio
codec. These are secondary specifications and need confirmation against
Amber-specific primary sources before being used as implementation constants.
The exact display panel and Wi-Fi combo chip remain unknown.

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
