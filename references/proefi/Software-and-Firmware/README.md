# ProEFI software and firmware archive notes

## Current direct official downloads

The download buttons can be bypassed by using their direct links on ProEFI's download host. Checked on 2026-12-20 with ranged GET requests; both returned the expected file type and bytes.

- V5.37 installer: [ProEFI_Setup537.exe](https://download.proefi.com/ProEFI_Setup537.exe) — 129,703,013 bytes.
- V6.63 installer: [proefi_setup.zip](https://download.proefi.com/proefi_setup.zip) — 213,367,877 bytes.

These current binaries were not captured by the Internet Archive. The links above are on ProEFI's own download host, not third-party mirrors.

## Repository copies

Copies downloaded from ProEFI's official host on 2026-12-20 are attached to the [IS300-Docs GitHub release](https://github.com/databonanza/IS300-Docs/releases/tag/proefi-software-v5.37-v6.63). They were renamed to show their version numbers:

- [ProEFI_Setup_V5.37.exe](https://github.com/databonanza/IS300-Docs/releases/download/proefi-software-v5.37-v6.63/ProEFI_Setup_V5.37.exe) — 129,703,013 bytes; SHA-256: `2a2af9aafabdae02b4490b1e9e40183745663bf52fdcfd429877228641cccf42`.
- [ProEFI_Setup_V6.63.zip](https://github.com/databonanza/IS300-Docs/releases/download/proefi-software-v5.37-v6.63/ProEFI_Setup_V6.63.zip) — 213,367,877 bytes; SHA-256: `ff2f261127557204410a7d38244bc9db45873ca42499be3f632146bbc790b627`.

## Archived ECU software installer

The Internet Archive has one captured ECU software installer:

- ProEFI V4 installer, captured 2016-03-04: [download from the archived capture](https://web.archive.org/web/20160304030809id_/http://download.proefi.com/ProEFI_SetupV4.exe)
- Captured size: 115,504,180 bytes
- Internet Archive CDX digest: `C3A4JU5RGVOZYB3J7YNPLM7KIAWTZRWQ`

This is a legacy V4 installer, not the current V6.63 software. The Internet Archive captures of ProEFI's software page link `proefi_setup.zip` (V6.63) and `ProEFI_Setup537.exe` (V5.37), but the installer binaries themselves have no archived captures. Their direct official links are currently reachable as listed above. V4 is too old to use directly with V6 firmware.

## ECU firmware and calibration availability

- ProEFI's archived [software page](https://web.archive.org/web/20250812021509/https://proefi.com/software/) says V6 software only works with V6-or-later ECU firmware; V4-or-earlier firmware must be updated to V5 before moving to V6.
- The archived [firmware page](https://web.archive.org/web/20260610091312/https://proefi.com/firmware/) contains no downloadable ECU firmware files.
- The archived [base calibration page](https://web.archive.org/web/20260610095855/https://proefi.com/base-calibrations/) lists an IS300 base calibration and an Evo base calibration, but the Xcal binaries are not captured by the Internet Archive.
- The Lexus folder contains the previously supplied 2JZ VVT ZIP with an IS300 `.xcal` and Pro128 `.pro128` file. No corresponding Eclipse package was recovered.

## Firmware update and new ECU file

The [ProEFI programming guide](programming-your-ecu.pdf) and [Offline ECU File guide](offline-ecu-file.docx) in this folder describe the update/build process. These guides were already present in the repository from the earlier ProEFI documentation request; I found no Internet Archive captures for their current 2025 upload URLs.

The production `.srz` used to build a new ECU programming file is distinct from an `.xcal` calibration. Community documentation confirms the workflow is **Create ECU File** → select the matching production SRZ → select the updated Xcal → save a new ECU file. Pro48 and Pro128 production SRZs differ. I found no public Pro128 production SRZ download to archive; ProEFI's public instruction PDFs are pinout/install documents, and the forum reference says production files are available through customer access. See [the SRZ search and build notes](firmware-update-build-ecu-file.md#srz-files-found-and-availability).

1. Confirm the ECU type and the correct application firmware. The included Lexus package's firmware file is for Pro128; do not use a Pro48 firmware file with a Pro128 ECU.
2. Open the existing calibration in Offline mode, make the needed changes, and save a new `.xcal` under a new filename.
3. Close and reopen ProEFI software. Choose **Create ECU File**, select the matching Pro128 production `.srz`, select the saved `.xcal`, and save the merged ECU file under a new name. Do not overwrite the source file; wait for file creation to finish.
4. Connect the CAN communication cable, turn the ignition on without starting the engine, reopen the software, and choose **Flash ECU**. Select the newly created ECU file and allow programming to complete without interrupting power or the cable.
5. When programming completes, switch the ignition off and wait 60 seconds before powering up again.

Use software compatible with the ECU's current firmware generation and the matching Pro128 production SRZ. The available archived V4 installer cannot stand in for the current V6 installer or a missing V6 production SRZ. The repository does not contain a recovered V6 production SRZ.

## Archive search limits

The Internet Archive has older directory listings of ProEFI download files, but a filename appearing in a directory listing is not a captured file. I found no downloadable captures for `AAHDSA_IS300Base.xcal`, `ADKARA_EVOBase.xcal`, V5.37, V6.63, or an Eclipse base calibration. I have not relabeled unrelated Evo files as Eclipse files.
