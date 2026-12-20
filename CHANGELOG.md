# Repository changelog

This changelog records the repository's content and organization changes. Vendor software changelogs are archived under `shared/emublack/Software/` and ProEFI installers are versioned in `shared/proefi/Software-and-Firmware/Installers/`.

## 2026-12-20

- Added an EMU Black archive separate from ProEFI and general vehicle documentation.
- Archived ECUMaster EMU Black V2 software 2.175 and V3 software 3.061, with vendor changelog PDFs and V3 migration/software guides.
- Added EMU Black hardware manual, pinout, technical drawing, generic wiring examples, file preparation and trigger setup guides.
- Added 2JZ Supra non-VVT-i V2 and V3 base map files and JZA80/SC300 PNP adapter manual under `2J/EmuBlack/`.
- Added the Evolution 8 4G63T EMU Black base map and Evolution 4–8 interconnector manual under `4G/EmuBlack/`. No Eclipse/Talon-specific EMU Black PNP map was listed in the catalog.
- Added RB20DET, RB25DET, R32/R33 RB26DETT, and R34 RB26DETT EMU Black base map files and the Nissan 76-pin adapter manual under `RB/EmuBlack/`.
- Added source and version/fitment notes to the platform-specific EMU Black READMEs. Files remain organized by platform and are not mixed with ProEFI archives.

## 2026-12-19

- Organized vehicle documentation into 2J, 4G, and RB platform sections.
- Added Toyota Supra ProEFI package, pinout, and 1995 and 1997–1998 wiring diagrams under `2J/Supra/`, separate from IS300 documentation.
- Archived ProEFI V5.37 and V6.63 installers using Git LFS.
- Added ProEFI research and pinouts for the Nissan Skyline RB platform.

## Earlier repository history

Use the Git commit history for changes preceding these dated summary entries.

## 2026-12-20 (README organization)

- Rewrote the root README as a repository-level guide to the 2J, 4G, and RB platform sections and the separate ProEFI and EMU Black archives.
- Kept IS300-specific wiring, transmission, HVAC, MPX, and ProEFI details in the 2J/IS300 README and made the 2J index explain the IS300/Supra split.
