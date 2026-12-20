# ProEFI firmware update and ECU file build

This summary follows the ProEFI programming and offline ECU file guides stored beside it. Match firmware and software to the ECU model and the vehicle application before flashing.

## Build a new ECU file

1. In ProEFI software, open the current calibration in **Offline** mode.
2. Make the required offline-only changes and save the calibration as a new `.xcal` file. Keep the original unchanged.
3. Close and reopen ProEFI software, then choose **Create ECU File**.
4. Select the `.pro128` file that matches the target Pro128 firmware/application. Select the new `.xcal` calibration when prompted.
5. Choose a new output name and location. Do not overwrite the source firmware/application file. Wait for the build to complete.

## Flash the new file

1. Connect the CAN communication cable to the computer and ECU.
2. Turn the ignition on without starting the engine.
3. In ProEFI software, choose **Flash ECU** and select the newly built `.pro128` file.
4. Let the softboot and firmware/calibration programming finish. Do not disconnect the cable or interrupt ECU power during programming.
5. When the software reports completion, turn the ignition off and wait 60 seconds before turning it back on.

## Version compatibility

The archived ProEFI software page says V6 software is for V6-or-later ECU firmware. It says V4-or-earlier firmware must first be updated to V5 before updating to V6. The only ECU installer captured by the Internet Archive is V4, so it is not suitable for building/flashing a V6 ECU file.

## Source guides

- [Programming your ECU](programming-your-ecu.pdf)
- [Offline ECU File](offline-ecu-file.docx)
- [Archived ProEFI software page](https://web.archive.org/web/20250812021509/https://proefi.com/software/)

The guide describes the vendor's documented sequence; it does not validate any calibration for a specific engine build. Preserve a known-good ECU file and verify the selected firmware family before flashing.
