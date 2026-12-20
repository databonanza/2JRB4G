# A650E automatic transmission — 2002–2005

Assignments below follow the 2002 EWD451U. Confirm 2003–2005 against the exact model-year diagram, ECU part number and equipment. The [2004 EWD545U](../../references/archives/is300-2004-ewd545u.pdf) is also available. Manual-transmission vehicles do not use this A650E control wiring. Factory engine and ECT control are integrated in the automatic ECU.

## Control and feedback pins

These are **factory engine ECU** terminals, not ProEFI pins. Paired entries are positive / negative as labeled on the EWD. Identify the connector face and cavity numbers in the [factory diagram](../../references/archives/is300-2002-2005-ewd451u.pdf) before probing.

| Signal | Factory ECU | Function |
|---|---|---|
| S1 | E6-19 | Shift solenoid |
| S2 | E6-18 | Shift solenoid |
| S3 | E6-17 | Shift solenoid |
| S4 | E6-16 | Shift solenoid |
| SLN+ / SLN− | E6-13 / E6-12 | Linear shift pressure |
| SLT+ / SLT− | E6-35 / E6-34 | Linear line pressure |
| SLU+ / SLU− | E6-11 / E6-10 | Linear lockup control |
| NC0+ / NC0− | E6-21 / E6-20 | OD direct clutch speed |
| SP2+ / SP2− | E6-23 / E6-22 | Output speed |
| OIL | E6-27 | ATF temperature signal |

At the transmission connector the corresponding terminals are S1 6, S2 12, S3 5, S4 11, SLN+ 3 / SLN− 9, SLT+ 2 / SLT− 8 and SLU+ 4 / SLU− 10. Confirm the connector designation and viewing direction against the EWD. The OIL sensor uses its specified sensor return.

## Factory operation

The A650E is a five-speed automatic with a torque-converter lockup clutch. Nominal forward ratios are 3.357, 2.180, 1.424, 1.000 and 0.753. Reverse is 3.431. Confirm the installed transmission variant.

The ECU selects shifts using vehicle/output speed, engine load or throttle, selector position, temperature and operating mode. Pedal demand can request a downshift. S1–S4 switch hydraulic circuits. SLN, SLT and SLU are linear solenoids for shift pressure, line pressure and converter clutch control respectively. NC0 and SP2 provide rotational feedback. Brake application and temperature can inhibit or release lockup. The ECU coordinates engine torque during shifts and monitors electrical faults and speed plausibility. Fault responses depend on the code and operating state.

## Factory solenoid state reference

The Toyota RM870E A650E operation chart gives these steady-state D-range combinations. They are reference states only. They do not specify shift overlap, pressure, lockup or transient timing. Confirm applicability to the installed valve body and ECU calibration.

| Gear | S1 | S2 | S3 | S4 |
|---|---|---|---|---|
| 1 | ON | OFF | OFF | OFF |
| 2 | ON | ON | OFF | OFF |
| 3 | OFF | ON | OFF | OFF |
| 4 | OFF | OFF | ON | OFF |
| 5 | OFF | OFF | OFF | ON |

The chart also distinguishes selector ranges. A controller must enforce range limits and safe transitions. Use a validated A650E controller calibration for operation.

## Replacing the controller

ProEFI publishes switch-logic transmission outputs for the Pro128 and states it does not support linear transmission solenoids. Obtain written firmware and output-driver confirmation from ProEFI. The three linear channels need suitable current-regulated drivers and calibrated control; a generic PWM output alone is insufficient.

Use a dedicated A650E-compatible transmission controller with a verified solenoid strategy and torque-reduction interface, or retain the factory controller while validating its required inputs. Confirm shift tables, speed sensor conditioning, pressure/current calibration, lockup slip strategy and fail-safe behavior. Do not connect paired solenoid terminals to ground or battery on assumption.

Log selector, speeds, temperature, commanded gear, actual ratio, converter slip and driver current. Validate on a controlled test setup with a transmission specialist before driving. Factory calibration tables and current maps have not been extracted here.

## Sources

- [EWD451U (2002 reference) wiring diagram](../../references/archives/is300-2002-2005-ewd451u.pdf) — engine/ECT and transmission circuits.
- [Toyota A650E new car features](https://lexus.solar3.eu/ncf/ncf204e/m_nf_0056.pdf)
- [Toyota engine and ECT control system](https://lexus.solar3.eu/ncf/ncf204e/m_nf_0063.pdf)
- [Lexus A650E solenoid bulletin](https://at-manuals.com/wp-content/uploads/2016/manuals/Manual%20A650E.pdf)
- [Pro128 specifications](https://proefi.com/product/pro128-ecu/)
- [Example A650E aftermarket controller wiring](https://maxxecu.se/webhelp/wirings-auto_transmission-toyota_a650e.html)

[Factory A650E operation chart](https://lexus.solar3.eu/rm/rm870e/m_at_0002.pdf)

[Custom controller development roadmap](../a650e-controller-development.md)

## Offline source copies

- [at-manuals-com-Manual-A650E-3586da26.pdf](../../references/source-archive/at-manuals-com-Manual-A650E-3586da26.pdf) — archived.
- [is300-rm870e-a650e.pdf](../../references/source-archive/is300-rm870e-a650e.pdf) — related chapter.
- [maxxecu-se-wirings-auto_transmission-toyota_a650e-010d72fe.html](../../references/source-archive/maxxecu-se-wirings-auto_transmission-toyota_a650e-010d72fe.html) — archived.
- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
