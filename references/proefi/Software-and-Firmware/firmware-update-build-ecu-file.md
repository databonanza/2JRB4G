# ProEFI firmware update and ECU file build

This summary follows the ProEFI programming and offline ECU file guides stored beside it. Match firmware and software to the ECU model and the vehicle application before flashing.

## Build a new ECU file

1. In ProEFI software, open the current calibration in **Offline** mode.
2. Make the required offline-only changes and save the calibration as a new `.xcal` file. Keep the original unchanged.
3. Close and reopen ProEFI software, then choose **Create ECU File**.
4. Select the production `.srz` file matching the Pro128 application, ECU firmware generation, and trigger/application configuration. Select the new `.xcal` calibration when prompted.
5. Choose a new output name and location for the merged ECU programming file. Keep the production SRZ and original calibration unchanged, and wait for the build to complete.

## Flash the new file

1. Connect the CAN communication cable to the computer and ECU.
2. Turn the ignition on without starting the engine.
3. In ProEFI software, choose **Flash ECU** and select the newly built ECU file. The output extension can depend on the software generation; older ProEFI instructions describe an `.srz` output.
4. Let the softboot and firmware/calibration programming finish. Do not disconnect the cable or interrupt ECU power during programming.
5. When the software reports completion, turn the ignition off and wait 60 seconds before turning it back on.

## Version compatibility

The archived ProEFI software page says V6 software is for V6-or-later ECU firmware. It says V4-or-earlier firmware must first be updated to V5 before updating to V6. The only ECU installer captured by the Internet Archive is V4, so it is not suitable for building/flashing a V6 ECU file.

## SRZ files found and availability

- The `.srz` is a production firmware/application file used as the base when ProEFI software creates a new ECU file from a calibration. The production file must match the target ECU and application; a Pro48 SRZ is not interchangeable with a Pro128 SRZ.
- ProEFI's current [Instructions page](https://proefi.com/instructions/) offers vehicle Pro128 instruction PDFs, including the [1998–2001 Lexus IS300/GS300/SC300 Pro128 pinout](https://download.proefi.com/Instructions/4851a%20-%20Pro128%201998-2001%20Lexus%20GS300-IS300-SC300.pdf), but these PDFs are not SRZ firmware files.
- A [Supramania ProEFI guide](https://www.supramania.com/threads/proefi-for-dummies-guide.171496/) says to select the applicable production SRZ when using **Create ECU File**, and notes Pro48 and Pro128 use different production files. This is community guidance for a JZ application, not an official ProEFI firmware download.
- Searches of ProEFI's public downloads/instructions and public forum results did not locate a downloadable Pro128 production `.srz`. The public [firmware page](https://proefi.com/firmware/) does not expose the file. The available SRZs therefore appear to require customer/dealer access; use the ProEFI customer download or obtain the matching production file from ProEFI/your authorized dealer. No unrelated ECU firmware or third-party SRZ has been added to this repo.

## Source guides

- [Programming your ECU](programming-your-ecu.pdf)
- [Offline ECU File](offline-ecu-file.docx)
- [Archived ProEFI software page](https://web.archive.org/web/20250812021509/https://proefi.com/software/)
- [Supramania ProEFI guide](https://www.supramania.com/threads/proefi-for-dummies-guide.171496/) (community source for the SRZ merge step)

The guide describes the vendor's documented sequence; it does not validate any calibration for a specific engine build. Preserve a known-good ECU file and verify the selected firmware family before flashing.
