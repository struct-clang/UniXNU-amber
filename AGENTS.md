# Amber porting notes

This repository is for bringing up UniXNU on the Yandex Phone, codename Amber.
The inherited Clover tree under `references/clover/` is reference material
only. Do not copy its board values, device tree, firmware assumptions, drivers,
or boot claims into Amber files without independent Amber evidence.

## Evidence and device safety

- Keep observations, inferences, and unknowns clearly separate.
- Cite public sources for sourced hardware facts and preserve the exact command
  output or log needed to support new claims, with personal identifiers removed.
- Do not record serial numbers, IMEIs, account data, or location in Git or the
  tracker.
- Do not unlock the bootloader, reboot to a special mode, boot an image, or
  write a device partition unless the user explicitly approves that specific
  operation after seeing its purpose and risk.
- A host build or emulator result does not prove that the phone boots or that a
  component works on Amber.
- Mark tracker areas `works` only when phone evidence demonstrates the result.

## Implementation

- Read the UniXNU porting and device repository documentation before adding an
  Amber board description or driver.
- Record the source for every hardware address, interrupt, clock, and memory
  range. Leave values unknown when evidence is missing.
- Keep Amber-specific code and configuration separate from the Clover reference
  snapshot until there is a verified reason to reuse a component.
- Use Rust for new tools, loaders, and services where supported by UniXNU; use
  C or C++ only for XNU, IOKit, or required ABI boundaries. Small development
  scripts may use Python but are not part of the shipped system.
- Do not claim a build, boot, or feature unless the relevant command and result
  have been observed and recorded.

## iOSOnAnd tracker

- Tracker page: pending device entry creation at `https://hackios.appaiproxy.com/`.
- Local preference: the user chose automatic status changes after phone boots,
  and automatic text progress or release posts. Media uploads still require
  asking each time.
- Only post public, evidence-backed facts. Never include personal data or
  vendor firmware files.
- Use the `iosonand-tracker` skill at `.claude/skills/iosonand-tracker/SKILL.md`
  for tracker commands and rules. Keep its CLI outside this repository.
