# 2JRB4G engine documentation

This repository organizes vehicle and ECU research by engine family and keeps ECU brand archives distinct. Use the matching platform folder for vehicle-specific material; shared software manuals are grouped by ECU brand.

## Engine sections

- [2J — Toyota 2JZ](2J/README.md): separate Lexus IS300 and Toyota Supra folders with vehicle-specific wiring and ProEFI material.
- [4G — Mitsubishi 4G63 / Eclipse and Talon](4G/README.md): ProEFI pinouts and the separate Evo 8/9 package. The Evo package is not Eclipse firmware.
- [RB — Nissan Skyline](RB/README.md): ProEFI and EMU Black material for Skyline applications.

## ECU-specific archives

- [EMU Black archive](shared/emublack/README.md): archived V2/V3 software, vendor changelogs, hardware documents, and wiring guides. Platform-specific maps and adapter manuals are under each platform’s `EmuBlack/` folder.
- [Repository changelog](CHANGELOG.md): dated summaries of content and organization changes.

## Shared ProEFI material

[Shared ProEFI software, accessories, and ECU build instructions](shared/proefi/README.md) includes the V5.37 and V6.63 installers, sensor and accessory references, and the general firmware/build workflow.

## Repository copies

The GitHub and private GitLab copies use the same project name, `2JRB4G`. Large ProEFI installers are tracked with Git LFS.
