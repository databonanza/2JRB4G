# A650E controller development

## Scope

Develop an independent transmission control unit (TCU) for the first-generation IS300 A650E automatic, with the ProEFI Pro128 controlling the engine. The factory engine/ECT ECU normally drives the transmission solenoids itself. The Pro128 publishes support for switch-logic transmission solenoids and explicitly excludes linear transmission solenoids. A custom TCU must handle the complete hydraulic control strategy.

This is a proposed engineering design. No board, firmware, pressure tables or vehicle calibration has been validated. Use the year-specific wiring guides for the actual harness.

- [2001 A650E pins and factory operation](2001/a650e-control.md)
- [2002–2005 A650E pins and factory operation](2002-2005/a650e-control.md)
- [Main README pin comparison](../README.md#a650e-transmission-pins)

## System architecture

    Pro128 engine ECU <---- verified CAN or protected discrete interface ----> TCU
                                                                             |
                     selector, brake, speeds, ATF temperature ------------->|
                                                                             |
                     S1–S4 switched drivers <--------------------------------|
                     SLN / SLT / SLU current drivers <----------------------|

The TCU owns all seven solenoids, shift decisions, lockup and transmission fault handling. The engine ECU owns engine torque. Only one controller may drive each solenoid. Retain factory starter and reverse interlocks unless a separately validated replacement is designed.

The Pro128 has two CAN channels, and ProEFI describes CAN expansion support in firmware 5z and later. Confirm with ProEFI whether the installed firmware can transmit and receive the required messages and honor torque-reduction requests. A CAN port alone does not establish a compatible protocol. If necessary, use verified discrete engine signals and a supported torque interface, or select another ECU integration method.

## Hardware requirements

| Block | Design requirements |
|---|---|
| MCU | Automotive-suitable MCU with hardware timers, ADC, CAN controller, watchdog, brownout handling and enough deterministic I/O. Use a protected CAN transceiver. |
| Power | Fused ignition/battery supply, reverse-polarity and transient protection, cranking brownout tolerance, filtered regulators and documented grounding. Validate load dump and electrical transients for the intended installation. |
| S1–S4 | Four protected switched drivers sized from measured coil current and the verified case-grounded wiring. Provide inductive energy handling and open/short diagnostics. |
| SLN, SLT, SLU | Three independent proportional-solenoid channels with current sensing, closed-loop current regulation, appropriate recirculation and fault detection. Determine topology, current range, PWM frequency and thermal limits from the actual coils and measurements. |
| Speed inputs | Two protected differential speed-sensor interfaces for NC0 and SP2. Verify sensor type, polarity, amplitude and minimum detectable speed. |
| Temperature | Protected ADC and calibrated bias network for the ATF thermistor. Check the factory resistance/temperature curve and open/short detection. |
| Selector and brake | Protected inputs for the transmission range switch and brake signal. Check truth tables, voltage levels and plausibility. Preserve park/neutral starter and reverse-lamp circuits. |
| Packaging | Sealed enclosure, rated connectors, strain relief, separate noisy power returns and sensor references, thermal analysis and service access. |
| Safety | Independent watchdog and hardware output inhibit. Define reset and loss-of-power behavior with a transmission specialist. Loss of power may select a hydraulic fallback gear and can be hazardous. |

Do not select driver ratings or calibration values from generic internet examples. Measure the installed valve body and consult component datasheets. A current-sense reference design is an engineering starting point, not a complete TCU.

## Harness and wiring

Use a removable mating harness. Disconnect the OEM ECU's transmission outputs before connecting TCU outputs. Verify connector orientation, continuity, insulation and year-specific ECU cavities against the factory EWD. Do not infer polarity from wire color alone.

The factory transmission solenoid connector E1 is shown below in the 2001 and 2002 reference diagrams. Verify the actual connector and cavity view before construction.

| E1 terminal | Circuit | TCU connection |
|---|---|---|
| 6 | S1 | Switched driver 1 |
| 12 | S2 | Switched driver 2 |
| 5 | S3 | Switched driver 3 |
| 11 | S4 | Switched driver 4 |
| 3 / 9 | SLN+ / SLN− | Shift pressure current channel |
| 2 / 8 | SLT+ / SLT− | Line pressure current channel |
| 4 / 10 | SLU+ / SLU− | Lockup and related pressure current channel |
| 1 / 7 | ATF temperature / sensor return | Thermistor measurement circuit |

S1–S4 are drawn with internal ground returns. Confirm continuity on the installed unit. Treat each linear pair as a dedicated circuit until the driver topology is established. Never connect a paired terminal to battery or ground by assumption.

NC0 and SP2 have separate paired speed-sensor wires. Route them to their respective conditioned inputs, preserving polarity and any shielding. The range switch, brake, engine speed and selector signals have separate paths. Consult the year-specific guides and factory EWD for ECU-side cavities. Record every splice and connector in an as-built harness drawing.

Use a fused supply and verify grounds under load. Separate sensor returns from solenoid current paths. Keep CAN termination consistent with the actual bus topology and verify bitrate and pinout with ProEFI. Do not parallel two active solenoid drivers.

## Factory characterization

1. Record the ECU part number, calibration ID, transmission identity, valve-body condition and existing DTCs. Establish a healthy stock baseline.
2. Collect factory service information, shift schedules and the solenoid state chart. Investigate authorized firmware analysis only if a reliable readout is available.
3. Log synchronized RPM, throttle, load, selector, brake, ATF temperature, NC0, SP2, solenoid states and linear coil currents. Use isolated or appropriately rated differential probes and current probes. Avoid loading the factory circuits.
4. Capture steady operation and each permitted upshift/downshift, converter engagement/release, temperature range and available shift mode. Use controlled facilities and qualified personnel.
5. Derive shift boundaries, hysteresis, pressure/current relationships, transition timing and lockup slip behavior. Record uncertainties and the conditions covered by each sample.

The published steady-state S1–S4 table is insufficient for shift transitions. SLN controls accumulator pressure, SLT controls line pressure, and SLU participates in lockup and clutch/brake pressure control. Their current-to-pressure relationships and timing must be characterized for the installed transmission.

## Firmware design

### Inputs and communication

Validate sensor range, freshness and plausibility on every cycle. Maintain timestamped RPM, load, throttle, speed, selector, brake and ATF temperature. Calculate actual gear from appropriate shaft speeds when valid. NC0 is an OD direct clutch speed signal and is not automatically turbine speed in every gear. Establish the correct kinematic relationships before calculating converter slip.

Define a CAN interface only after confirming ProEFI support. A proposed message set includes engine RPM and load from the ECU, gear and fault status from the TCU, and shift torque requests with acknowledgment where supported. Specify IDs, byte order, scaling, update periods, validity, timeouts and bus-off behavior. These are proposed fields, with no assigned ProEFI CAN IDs.

### Control sequence

1. **Startup:** self-test, validate range and sensors, keep outputs in the validated startup state.
2. **Gear selection:** select a permitted target using speed, load, range, temperature and mode. Apply hysteresis and minimum dwell to avoid gear hunting.
3. **Shift preparation:** check conditions and request a bounded engine torque reduction if supported. Confirm the response or use a separately validated strategy.
4. **Shift execution:** sequence S1–S4 and command calibrated SLN, SLT and SLU current profiles. Manage clutch overlap and pressure throughout the transition.
5. **Verification:** compare observed speed relationships with the expected gear within a calibrated time window. Restore torque progressively when the shift is complete.
6. **Lockup:** enable only in validated conditions. Control slip using the correct speed signals, release on applicable brake, temperature or fault conditions, and monitor for excessive slip.
7. **Fault handling:** detect open/short coils, overcurrent, overtemperature, invalid range, speed disagreement, stalled shifts, low voltage and CAN loss. Log faults and enter a tested fallback appropriate to vehicle state.

Do not prescribe universal current, duty, delay or pressure values. Hydraulic response varies with temperature, wear and torque. Validate all limits with a transmission specialist.

## Development roadmap

| Stage | Work | Exit evidence |
|---|---|---|
| 1. Requirements | Confirm transmission variant, EWD pins, ProEFI interface and controller ownership. | Reviewed I/O list and compatibility decision. |
| 2. Baseline | Capture factory signals and service schedules across operating conditions. | Time-aligned logs and documented coverage. |
| 3. Electronics | Prototype protected power, drivers, current sensing, speed inputs and CAN. | Bench tests for current accuracy, thermal limits, shorts and supply transients. |
| 4. Firmware | Implement input validation, state machine, current loops, logging and diagnostics. | Simulation and hardware-in-loop tests pass. |
| 5. Hydraulic calibration | Characterize current versus pressure, shift overlap and lockup on a suitable test rig. | Specialist-reviewed pressure and transition limits. |
| 6. Integration | Validate engine torque coordination and communication loss behavior. | Recorded request/response and fault tests. |
| 7. Vehicle validation | Conduct controlled testing over temperature and load with instrumentation. | Repeatable shifts, safe fault response and documented acceptance criteria. |
| 8. Release | Freeze hardware, firmware, calibration and harness versions. | Reproducible build, rollback plan and service instructions. |

## Validation and risks

Test with dummy loads before connecting solenoids. Use hardware-in-loop simulation to inject sensor dropouts, short circuits, power interruptions and CAN loss. Verify driver shutdown and watchdog behavior with an independent observer. Hydraulic testing requires correct fluid level, temperature monitoring and pressure instrumentation.

Premature engagement, clutch tie-up, insufficient pressure or uncontrolled lockup can damage the transmission or cause loss of vehicle control. Do not road-test an uncalibrated controller. Keep a stock rollback harness and use qualified transmission personnel and a controlled test facility.

## References

- [Toyota A650E control features](https://lexus.solar3.eu/ncf/ncf204e/m_nf_0063.pdf)
- [Toyota A650E operation chart](https://lexus.solar3.eu/rm/rm870e/m_at_0002.pdf)
- [Toyota A650E diagnostics](https://lexus.solar3.eu/rm/rm870e/m_di_0240.pdf)
- [Pro128 specifications](https://proefi.com/product/pro128-ecu/)
- [TI proportional-solenoid current sensing reference](https://www.ti.com/tool/TIDA-01506)
- [Analog Devices solenoid current measurement](https://www.analog.com/en/resources/analog-dialogue/articles/current-measurement-in-solenoids.html)
- [MaxxECU PRO A650E wiring example](https://maxxecu.se/webhelp/wirings-auto_transmission-toyota_a650e.html) — an existing implementation for comparison, with separate integration requirements.

## Offline source copies

- [is300-rm870e-a650e.pdf](../references/source-archive/is300-rm870e-a650e.pdf) — related chapter.
- [maxxecu-se-wirings-auto_transmission-toyota_a650e-010d72fe.html](../references/source-archive/maxxecu-se-wirings-auto_transmission-toyota_a650e-010d72fe.html) — archived.
- [proefi-pro128.html](../references/archives/proefi-pro128.html) — archived.
- [solenoid-current-note.md](../references/source-archive/solenoid-current-note.md) — original unavailable.
- [www-ti-com-TIDA-01506-54670cfd.html](../references/source-archive/www-ti-com-TIDA-01506-54670cfd.html) — archived.

[Complete source archive index](../references/source-archive/README.md)
