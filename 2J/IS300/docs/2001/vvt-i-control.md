# VVT-i control — 2001

Assignments below follow the 2001 diagram.

## Factory operation

The 2JZ-GE uses hydraulic intake-cam phasing. An ECU duty-controlled oil control valve (OCV) directs pressurized oil to the cam actuator. Cam and crank position signals allow the ECU to estimate actual phase and close the loop toward its target. Toyota describes approximately 47 crankshaft degrees of authority for this application. Oil temperature, pressure and mechanical condition affect response.

The target depends on engine speed and load, with operating-condition corrections. Toyota describes retarded timing at idle/light load for stable combustion, advance in portions of the operating range to improve torque and efficiency, and different targets at high speed/load. These are qualitative operating regions. Exact factory ROM tables and duty values are not publicly established by the sources used here.

## Calibration interpretation

The basic control relationship is target phase = table lookup by speed and load plus applicable corrections. Actual phase is measured relative to crank position. The controller adjusts OCV duty to reduce phase error. Advance and retard change valve overlap, which affects idle stability, pumping losses and torque.

Toyota's engine features description provides an operating-region illustration. It does not publish the full numeric target or feedback-controller tables. Treat a new RPM/load map as a calibration project. Log coolant temperature, oil condition, RPM, load, target angle, measured angle and duty when validating it.

## Wiring and ProEFI

| Circuit | Factory ECU |
|---|---|
| OCV+ / OCV− | E7-18 / E7-17 |

Check the [factory EWD](../../references/2001_IS300_Wiring_Diagram.pdf) and driver topology before attaching the valve. Verify Pro128 variable-cam support, compatible cam/crank inputs, output current, polarity, flyback protection and permitted PWM frequency with ProEFI. Do not assume both factory OCV wires are ground-referenced.

Configure the trigger pattern and mechanical base phase first. Calibrate measured versus commanded phase in crankshaft degrees, confirm direction and limits, then tune the target by RPM/load and temperature. Enable closed-loop control only after verifying sensor sync and valve operation. Log target, actual phase, duty and faults. Establish a safe fallback for loss of sync or oil-control response.

## Sources

- [EWD413U](../../references/2001_IS300_Wiring_Diagram.pdf)
- [Toyota 2JZ-GE engine control new car features](https://jzgte.com/tech/jce10/New%20Features%20-%20Engine%20Control%20System.pdf)
- [Pro128 specifications](https://proefi.com/product/pro128-ecu/)

## Offline source copies

- [jzgte-com-New-Features---Engine-Control-System-56a7012b.pdf](../../references/source-archive/jzgte-com-New-Features---Engine-Control-System-56a7012b.pdf) — archived.
- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
