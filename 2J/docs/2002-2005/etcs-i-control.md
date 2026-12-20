# ETCS-i electronic throttle — 2002–2005

Assignments below follow the 2002 EWD451U. Confirm 2003–2005 against the exact model-year diagram, ECU part number and equipment. The [2004 EWD545U](../../references/archives/is300-2004-ewd545u.pdf) is also available.

## Factory operation

The IS300 uses an electronic throttle with a cable/link mechanism, pedal-position sensing, dual throttle-position feedback, a motor and a magnetic clutch. The ECU compares redundant signals and commands motor movement toward a target based on pedal demand and operating conditions. Idle control, cruise, traction/stability requests and transmission shift coordination can influence the target.

The clutch and mechanical linkage provide a limited mechanical fallback under specified faults. The ECU can disable motor/clutch operation when it detects implausible signals. Exact fallback depends on the fault and hardware condition.

The pedal-to-throttle relationship can vary with RPM and operating mode. The ECU compares VPA/VPA2 and VTA/VTA2 against their expected relationships, controls the motor toward the requested angle and manages the clutch. The fallback linkage has limited authority. The motor and clutch are separate electrical loads.

## Factory connections

| Circuit | Factory ECU |
|---|---|
| Throttle motor M+ / M− | E7-3 / E7-2 |
| Magnetic clutch CL+ / CL− | E7-10 / E7-9 |
| Pedal VPA / VPA2 | E4-33 / E4-32 |
| Throttle VTA / VTA2 | E7-25 / E7-24 |
| Sensor VC / E2 | E4-35 / E4-34 |

These labels are from the [EWD](../../references/archives/is300-2002-2005-ewd451u.pdf). Confirm sensor reference sharing and connector orientation before testing.

## ProEFI integration

The Pro128 advertises DBW capability. Confirm support for this specific cable/link throttle, magnetic clutch, motor current, dual-sensor correlation, sensor supply and independent fault shutdown with ProEFI. The clutch requires its own verified driver and safety strategy. Never connect it to a motor output by guesswork.

Use a supported throttle/pedal assembly if factory compatibility cannot be verified. Have a qualified installer validate travel limits, spring return, clutch release, sensor plausibility and loss-of-signal behavior on a controlled setup. Verify brake and torque interlocks before operating the vehicle. No factory throttle calibration tables have been extracted.

## Sources

- [EWD451U (2002 reference)](../../references/archives/is300-2002-2005-ewd451u.pdf)
- [Toyota engine control new car features](https://jzgte.com/tech/jce10/New%20Features%20-%20Engine%20Control%20System.pdf)
- [Lexus electronic throttle training](https://media.lexus.ca/content/dam/media-lexus/general/fact-sheets/Tab_9_-_Electronic_Throttle_Control_System_-_How_it_works.pdf)
- [Pro128 specifications](https://proefi.com/product/pro128-ecu/)

## Offline source copies

- [jzgte-com-New-Features---Engine-Control-System-56a7012b.pdf](../../references/source-archive/jzgte-com-New-Features---Engine-Control-System-56a7012b.pdf) — archived.
- [media-lexus-ca-Tab_9_-_Electronic_Throttle_Control_System_-_How_it_works-48682f01.pdf](../../references/source-archive/media-lexus-ca-Tab_9_-_Electronic_Throttle_Control_System_-_How_it_works-48682f01.pdf) — archived.
- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
