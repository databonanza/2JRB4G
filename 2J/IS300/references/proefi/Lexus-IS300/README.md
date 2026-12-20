# ProEFI material — Lexus IS300

## Archived pinout instructions

- [Pro128 Lexus GS300/IS300/SC300 pinout, 1998–2001](pro128_1998-2001_lexus-pinout.pdf) — Internet Archive capture from 2024-08-12: https://web.archive.org/web/20240812062128id_/http://download.proefi.com/Instructions/4851a%20-%20Pro128%201998-2001%20Lexus%20GS300-IS300-SC300.pdf
- [Pro48 Lexus IS300 pinout, 2002–2005](pro48_2002-2005_lexus-pinout.pdf) — this is for Pro48, not Pro128; Internet Archive capture from 2024-08-12: https://web.archive.org/web/20240812062240id_/http://download.proefi.com/Instructions/4850b%20-%20Pro48%202002-2005%20Lexus%20IS300%202JZGE.pdf

The ProEFI instructions page links the same 1998–2001 Pro128 document in its later IS300 listing. It does not provide a distinct 2002–2005 Pro128 pinout in the captured material.

## Calibration and firmware package already in this repository

- [AAHDSA 2JZ VVT base package](AAHDSA_2JVVTBase.zip) — this package was copied from the URL supplied earlier in this conversation, not recovered from an Internet Archive capture. It contains `AAHDSA6ca_IS300Base.xcal`, `AAHDSA6cza_PROD.pro128`, and `AAHDSA6cza.dll`.

ProEFI's archived [IS300 vehicle page from 2023](https://web.archive.org/web/20231001162629/https://proefi.com/vehicles/lexus/is300/) also links `AAHDSA_2JVVTBase.zip` as Pro128 firmware. The Internet Archive has no captured binary for that URL; the ZIP above is the copy supplied earlier in this conversation.

The current official [ProEFI Vehicles page](https://proefi.com/vehicles/) still links `AAHDSA_2JVVTBase.zip` for the IS300 Pro128 application. The package contains `AAHDSA6cza_PROD.pro128` (production file), `AAHDSA6cza.dll`, and `AAHDSA6ca_IS300Base.xcal` (base calibration). See the [shared build and firmware notes](../../../../shared/proefi/Software-and-Firmware/firmware-update-build-ecu-file.md#production-firmware-files-found).

The archived [Base Calibrations page, captured 2026-06-10](https://web.archive.org/web/20260610095855/https://proefi.com/base-calibrations/) lists `AAHDSA_IS300Base.xcal`, but the Internet Archive has no captured binary for that exact URL. The ZIP above is therefore preserved as the available IS300 base package, with its distinct filename and source noted.

## SHA-256 checksums

- `pro128_1998-2001_lexus-pinout.pdf`: `67b927887824595ea41eaa1188cea7efc571cddd3a10804042d6ce06792a6226`
- `pro48_2002-2005_lexus-pinout.pdf`: `20a62c868dc702940a5d34dacf9cc06e2b2f5a99728b4d018b3e8ef6d9faac2a`
- `AAHDSA_2JVVTBase.zip`: `c67e986a3d071b1b22183580568e74dbb4c86122c1900281790f442767e25bc6`
