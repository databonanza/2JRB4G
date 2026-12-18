# Removing the stock engine ECU

Goal: operate a 2001 Lexus IS300 with a ProEFI Pro128 and retain factory functions. This is a proposed engineering design. Complete feature parity has not been demonstrated.

## Architecture

The Pro128 handles engine management. A separate gateway provides the missing body-network communications and protected hardwired I/O as needed.

    Pro128 <-- CAN --> Gateway MCU
                         |-- protected BEAN port 1 --> body ECU side
                         |-- protected BEAN port 2 --> A/C side
                         |-- protected I/O --> verified factory circuits

Keep the factory body ECU, meter, A/C assembly, window master and security modules. The window master has a separate MPX3 link to the body ECU. Leave it intact unless testing shows a need to interface with it.

## Harness connection

At engine ECU E4 in EWD413U, terminal 27 is MPX2 (orange, body ECU side) and terminal 28 is MPX1 (blue, A/C side through IA1-16). See PDF page 12 and [network map](mpx-network.md).

Use a removable mating harness. Capture both sides with the original ECU installed. Toyota uses ring and bus arrangements, and the schematic does not prove what forwarding occurs inside the ECU. Determine whether the segment needs active forwarding, message generation or a verified passive path before wiring the replacement. Do not join these wires blindly. Two protected BEAN interfaces are a design provision pending measurement.

## Responsibilities

| Function | Replacement or verification |
|---|---|
| Tachometer and speedometer | Verify dedicated pulse inputs, drive levels and scaling. Provide protected pulse outputs where needed. |
| Coolant display | Determine whether the meter expects MPX data or another input and reproduce the verified format. |
| Fuel gauge | Preserve factory sender wiring. |
| A/C | Trace separate request and compressor permission circuits. Implement engine load response and compressor protections in the appropriate controller. |
| Warning lamps | Map each hardwired or MPX warning, including engine faults. Preserve genuine fault indications. |
| Cruise | Requires compatible throttle control, brake interlocks and a validated cruise strategy. |
| Automatic transmission | Requires a compatible controller and calibrated shift/lockup logic. Verify Pro128 capabilities for the installed transmission. |
| ABS and traction | Retain ABS hardware; see [traction control](traction-control.md) for independent Pro128 speed inputs. Resolve factory TRAC interaction. |
| Security | Retain authorized security integration and verify immobilizer compatibility with a qualified installer. |
| Windows, locks, interior lighting | Keep original local body controls and verify operation after removing the engine ECU. |
| Diagnostics and emissions | Verify applicable requirements, diagnostic access and engine fault reporting. Standalone support may differ from factory. |

## Hardware

Use an automotive-suitable MCU with timer capture, CAN controller, watchdog and sufficient protected BEAN interfaces. Add a CAN transceiver, fused and transient-protected power supply, protected digital inputs and appropriately rated output drivers. Use analog or pulse interfaces only for circuits verified to require them.

The [BeanMPX project](https://github.com/fiztech-code/BeanMPX) is a reference for interface research. Validate voltage levels, idle state and timing on this vehicle. Never attach MPX directly to GPIO or CAN-H/CAN-L. Verify CAN bitrate and termination with ProEFI before connecting.

## Firmware

1. Capture BEAN edges through protected interfaces and decode timing, framing, addressing, integrity checks and periodic traffic.
2. Maintain a timestamped signal database with units, scaling, direction, update rate and validity.
3. Translate only verified signals to the Pro128's supported CAN channels. Obtain CAN IDs, byte order, scaling and receive/transmit support from ProEFI for the installed firmware.
4. Generate factory messages and hardwired outputs from validated ProEFI data. Respect timing and avoid duplicate transmitters.
5. Reject stale or invalid data and implement tested fault behavior. Start in listen-only mode. Keep security authorization and safety-critical controls outside unvalidated translation logic.

For example, an A/C request may arrive on a dedicated wire. The controller responsible for engine management must handle load and protection logic before the verified compressor permission path is driven. Confirm the actual wiring and polarity.

## Validation

1. Record baseline behavior and diagnostic codes with the stock ECU.
2. Log both MPX sides during controlled changes to ignition, doors, locks, windows, HVAC and engine state.
3. Bench-test the gateway with current-limited supplies and original modules. Confirm framing and CAN interpretation independently.
4. Test one noncritical display signal first. Check network errors, wake/sleep current and missing-message behavior.
5. Validate HVAC protections, gauges, warnings, transmission, cruise, security and ABS interaction individually with qualified help.
6. Remove the stock ECU only after the required functions pass. Keep a rollback harness.

The [gateway design](mpx-can-gateway.md) describes the translation approach. A Kvaser USB-CAN interface can monitor the ProEFI CAN side with compatible software. BEAN capture requires its own protected interface.

## References

- [2001 factory wiring diagram](../references/2001_IS300_Wiring_Diagram.pdf)
- [Pro128 specifications](https://proefi.com/product/pro128-ecu/)
- [Toyota multiplex topology training](https://static.nhtsa.gov/odi/inv/2021/INRD-PE21005-17299.pdf)
