# SDM630 pipeline probe

This directory makes the host-only SDM630 probe reproducible from this
repository. It is a **probe**, not an Amber board description:

- `device/` selects the XNU `SDM630` machine, the pinned iPadOS profile, the
  ArmCpu/ArmDTPlatform archives, and the device patch series.
- `soc/` supplies the Amber SoC patch series and is referenced from
  `device/feeds.toml` by a relative local path.

The canonical Amber patches remain in [`../drafts`](../drafts). The series
files reference them with relative paths, so there is one copy of each patch.
`soc/patches/xnu/sheng-platform-power.patch` is copied from the pinned UniXNU
`patches/xnu` tree because the generic boot-progress patch uses its guarded
insertion as context. Its feature is off (`XNU_SHENG_PMGR=0`); it is not an
Amber power implementation.

## Build

From the pinned UniXNU checkout:

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
export PATH=/opt/homebrew/bin:$PATH   # python3 must be 3.11+ for tomllib

./unixnu defconfig amber_probe_defconfig -D /path/to/UniXNU-amber/pipeline/device
./unixnu build kernel -D /path/to/UniXNU-amber/pipeline/device
```

The probe board name is `amber-sdm630-pipeline`, so the outputs land under
`out/amber-sdm630-pipeline/ipados-17.7.11-21H461/amber_probe/`. Use a separate
`--out` root if an earlier probe with the same board name must be preserved.

The defconfig deliberately does not link a scratch `arm64_platform_sleep_hook`
archive. The definition comes from `drafts/amber-sdm630-machine.patch`; the
clean build in `notes/porting-feasibility.md` verifies that.

## Limits

The build is host-only. It does not define an Amber memory map, firmware
handoff, storage, display, interrupt ownership, or board identity, and it does
not produce a bootable Amber image. The prelink components are still the
pinned iPadOS donor's board drivers. See
[`../notes/porting-feasibility.md`](../notes/porting-feasibility.md) for the
command output and the open device-side checks.
