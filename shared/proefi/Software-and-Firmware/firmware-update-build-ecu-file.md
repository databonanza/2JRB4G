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

## Production firmware files found

- The current ProEFI software uses production `.pro128` files in the publicly linked vehicle ZIP packages; legacy forum instructions refer to the production file as `.srz`. Select a production file matching the target ECU family, vehicle application, and firmware generation.
- **Lexus IS300:** ProEFI's [Vehicles page](https://proefi.com/vehicles/) links `AAHDSA_2JVVTBase.zip` as the Pro128 firmware for IS300. The [2J repository copy](../../../2J/IS300/references/proefi/Lexus-IS300/AAHDSA_2JVVTBase.zip) contains `AAHDSA6cza_PROD.pro128`, `AAHDSA6cza.dll`, and `AAHDSA6ca_IS300Base.xcal`. The archive is 969,442 bytes; SHA-256 `c67e986a3d071b1b22183580568e74dbb4c86122c1900281790f442767e25bc6`.
- **Mitsubishi Evo 8/9:** ProEFI's [Vehicles page](https://proefi.com/vehicles/) links `ADKARA_EVO.zip` as Pro128 firmware for Evo 8/9. A copy is archived at [ADKARA_EVO_ProEFI128_firmware_and_calibration.zip](../../../4G/references/proefi/Mitsubishi-Eclipse/Firmware-Related/ADKARA_EVO_ProEFI128_firmware_and_calibration.zip); it contains `ADKARA6cza_PROD_hdr.pro128`, `ADKARA6cza.dll`, and `ADKARA_EVOBase.xcal`. The archive is 864,314 bytes; SHA-256 `30b432ba7aca90ccf42260ddca57e1871761bdebe4cc99b7143247af472eb84c`. This is Evo firmware and calibration, not Eclipse/Talon firmware.
- ProEFI's [Instructions page](https://proefi.com/instructions/) provides Pro128 install/pinout PDFs, not firmware files. Public forum documentation describes merging the updated calibration with the matching production file; it notes the Pro48 and Pro128 production files differ. See the [Supramania ProEFI guide](https://www.supramania.com/threads/proefi-for-dummies-guide.171496/) for the community description of that workflow.
- The public [Eclipse/Talon Pro128 link](https://proefi.com/download/ADCABA_5sf.zip) currently returns 404. I found no retrievable official Eclipse Pro128 package. The Evo package above is kept in its separate Mitsubishi section and is not represented as an Eclipse replacement.

## Source guides

- [Programming your ECU](programming-your-ecu.pdf)
- [Offline ECU File](offline-ecu-file.docx)
- [Archived ProEFI software page](https://web.archive.org/web/20250812021509/https://proefi.com/software/)
- [Supramania ProEFI guide](https://www.supramania.com/threads/proefi-for-dummies-guide.171496/) (community source for the production-file merge step)

The guide describes the vendor's documented sequence; it does not validate any calibration for a specific engine build. Preserve a known-good ECU file and verify the selected firmware family before flashing.
