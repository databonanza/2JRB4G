# Designing an All4Swap-style interface for the 2001 IS300

Offline copies of the linked external references are listed in the [archive index](../../references/archives/README.md).

## Scope

The goal is a removable signal converter that lets a ProEFI Pro128 replace the stock engine ECU while retaining the supported cluster and A/C functions. This is a functional design proposal. No firmware, PCB or vehicle validation has been completed.

## What the commercial device documents

All4Swap advertises RPM conversion, coolant display, fuel gauge and low-fuel behavior, A/C clutch relay control, A/C idle-up and optional fan relay control. Ambient temperature, electrical-load idle-up and ECT Power/Snow integration have restrictions tied to the replacement ECU. Aftermarket ECUs require an appropriate analog version. The product page does not promise full factory feature parity.

The vendor publishes separate MPX-to-MPX and analog-to-MPX / CAN-to-MPX wiring manuals. Its MPX-to-MPX manual describes the stock engine ECU MPX terminals as internally connected and its converter as a single MPX connection. It also describes connected MPX terminals at the cluster. This is a useful lead for the 2001 vehicle. Verify continuity on the disconnected stock ECU and relevant harness before relying on it. Earlier two-port gateway proposals in this repository are provisional.

The manuals describe different hardware/firmware variants. The product name CANVerter does not establish that its CAN ports accept arbitrary Pro128 messages. The exact internal circuit, firmware, message definitions and 2001 US compatibility are unverified.

## Candidate vehicle connections

At the stock engine ECU, EWD413U labels MPX2 at E4-27 (orange) and MPX1 at E4-28 (blue). See PDF pages 4 and 12 and the [network map](mpx-network.md). Check the connector identification and cavity view against the car before constructing an adapter.

The vendor describes a single-wire MPX connection. If continuity and waveform tests confirm a shared bus on this car, a protected single BEAN transceiver can be tapped onto the intact network with the stock ECU removed. If the ports are isolated or forwarding is required, use a verified two-port design. Do not connect MPX to CAN-H or CAN-L.

Use an ignition-switched fused supply and the verified factory ground reference. The vendor's own connector pin numbers apply only to its product. A custom board needs its own pinout.

## Functional design

| Feature | Proposed input | Proposed output / work |
|---|---|---|
| Coolant | Pro128 CAN if supported, or dedicated conditioned sensor signal | Encode verified cluster MPX temperature and status. Avoid loading the ECU sensor circuit. |
| Fuel gauge / low fuel | Preserve factory sender circuit; capture original MPX traffic | Determine which ECU messages affect gauge and low-fuel warning. Validate across full range. |
| RPM | Pro128 tach output or supported CAN RPM | Drive cluster tach with verified voltage, polarity and pulses per revolution. Apply ratio only if required. |
| Oil / charge warnings | Verified factory switch or alternator signals and ECU status | Preserve hardwired paths; generate required MPX bits or protected outputs. Never suppress real faults. |
| A/C request | Verified cabin request circuit or decoded MPX | Send request to Pro128 using supported input; obtain permission after engine protection checks. |
| A/C clutch | Validated permission, pressure and compressor protection inputs | Protected relay driver with fail-off behavior. Preserve factory pressure and temperature protections. |
| Idle-up / electrical load | A/C request and verified load signals | Configure Pro128 idle compensation. Verify whether its firmware accepts the needed inputs. |
| Cooling fan | Coolant temperature and A/C request | Optional protected relay output or compatible fan controller. Verify existing fan wiring and fail-safe strategy. |
| Power / Snow | Factory switches and transmission controller | Requires compatible transmission strategy. Leave unsupported until validated. |
| Ambient temperature | Original sensor or supported ECU data | Needed only if the retained HVAC/ECU combination expects it. Verify sensor sharing. |

The converter does not automatically replace cruise control, electronic throttle safety, transmission control, emissions diagnostics, security or ABS/TRAC logic. See [stock ECU replacement](stock-ecu-replacement.md).

## Hardware requirements

- Automotive-suitable MCU with timer capture, nonvolatile configuration, watchdog and CAN controller or external controller.
- Protected BEAN physical interface. Use the [BeanMPX project](https://github.com/fiztech-code/BeanMPX) as a research reference and validate its electrical design against the car.
- Automotive CAN transceiver and optional termination provision. Verify bitrate, termination and Pro128 CAN definitions first.
- Fused power input, reverse-polarity and load-dump protection, regulated supply and brownout handling.
- Protected digital inputs, high-impedance analog inputs if needed, and protected tach/relay drivers sized for actual loads. Use flyback protection for relay coils.
- Removable mating harness, test points, enclosure and strain relief. Identify all grounds and keep SRS circuits untouched.

## Firmware

1. Capture the original BEAN bus with a protected interface. Determine frame timing, addressing, checksums, arbitration and periodic messages.
2. Record stock behavior during controlled changes to RPM, coolant temperature, fuel level, key state and A/C requests. Correlate hardwired signals with captures.
3. Build a signal table with source, units, scaling, frame ID, direction, update interval and timeout. Mark unverified entries explicitly.
4. Obtain the supported Pro128 CAN receive/transmit map from ProEFI. If the installed firmware lacks configurable CAN channels, use verified analog or digital I/O for the required data.
5. Implement a scheduler, frame validation, signal conversion and output drivers. Include stale-data handling and safe defaults. Keep A/C disabled when required protection signals are missing.
6. Add a passive logging mode and diagnostic counters. Avoid transmitting duplicate messages while the factory ECU is connected.

## Validation

Start with an intact vehicle and record baseline behavior and DTCs. Confirm physical continuity with power off and modules disconnected as appropriate. Scope both MPX terminals before deciding on topology. Bench-test the interface with current-limited power and a cluster before connecting outputs to the car.

Test one display function at a time. Verify fuel level and warning states, tach scaling, temperature, HVAC request and compressor protection, fan behavior, startup/shutdown and sleep current. Test disconnected sensors, stale CAN data and power interruptions. Check factory diagnostic codes and restore the original harness if unexpected faults appear.

## Open questions

- Does the actual 2001 ECU show continuity between terminals 27 and 28, and how is traffic handled?
- Which messages and hardwired inputs are required for each cluster and HVAC function?
- Which CAN frames can this Pro128 firmware transmit and receive?
- What are the verified input/output polarities, voltage limits and relay loads?
- Which features depend on the transmission and installed equipment?

## Sources

- [All4Swap IS200/300 product description](https://all4swap.com/product/is300)
- [All4Swap manuals index](https://all4swap.com/man)
- [U707 MPX and analog wiring manual](https://all4swap.com/images/man_en/u707_mpx_altezza_110_en.png)
- [CANVerter / MPX Gate wiring manual](https://all4swap.com/images/man_en/c2e_mpx_altezza_110_en.png)
- [2001 factory wiring diagram](../../references/2001_IS300_Wiring_Diagram.pdf)
- [ProEFI Pro128 specifications](https://proefi.com/product/pro128-ecu/)

## Offline source copies

- [all4swap-can-mpx.png](../../references/archives/all4swap-can-mpx.png) — archived.
- [all4swap-u707.png](../../references/archives/all4swap-u707.png) — archived.
- [all4swap-manuals.html](../../references/archives/all4swap-manuals.html) — archived.
- [all4swap-is300.html](../../references/archives/all4swap-is300.html) — archived.
- [beanmpx-master.zip](../../references/archives/beanmpx-master.zip) — archived.
- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
