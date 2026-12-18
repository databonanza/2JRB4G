# Factory MPX network — 2001 IS300

Source is the supplied US-market EWD413U, especially PDF pages 12–15 (printed section 10) and 30–31 (combination meter), 34–35 (automatic A/C). Confirm market, build date and equipment before applying these paths.

## Network paths

The diagram shows MPX ports on multiple modules. Treat the wiring as a set of linked communication segments. Do not splice every MPX terminal together. MPX+ and MPX− labels do not mean CAN-H and CAN-L.

| Segment | Factory endpoints | Wire |
|---|---|---|
| Body to engine | Body ECU B6 pin 7 MPX1 to engine ECU E4 pin 27 MPX2, via 1G pin 1 | O |
| Engine to A/C | Engine ECU E4 pin 28 MPX1 to A/C assembly A12 pin 1 MPX−, via IA1 pin 16 | L |
| A/C to meter | A/C A13 pin 8 MPX+ to combination meter C9 pin 21 MPX− | O |
| Meter to theft deterrent | C9 pin 20 MPX+ to theft deterrent T6 pin 8 MPX2 | L |
| Theft deterrent to body | T6 pin 7 MPX1 to body ECU B6 pin 5 MPX2 | O |
| Window master link | Body ECU B6 pin 6 MPX3 to power window master P9 pin 18 TX, via 1B pin 10 | Y-R |

Engine connector identifiers follow PDF page 4. Check the connector list and physical cavity orientation before constructing a harness. O orange, L blue, Y-R yellow with red stripe. The separate window link needs its own electrical/protocol verification.

The engine ECU occupies a position in the main path. Removing it can interrupt communication. Retain the stock ECU on its MPX connections with appropriate power if feasible, or validate a bypass/active replacement for that segment. Do not bridge ports blindly. Whether the stock ECU can remain powered without faults depends on the rest of the installation.

## Functions and boundaries

| Module | Functions / connections to preserve |
|---|---|
| Body ECU | Door locking and unlock logic, courtesy and interior lighting, door/key/parking-related inputs, body warning and buzzer functions; interfaces with window master and theft deterrent. Many switches and actuators are wired directly to the ECU. |
| Combination meter | Gauge and warning display, door/seatbelt and powertrain status. Tachometer, speedometer, fuel sender and some warning lamps also have dedicated electrical inputs; verify each path. |
| A/C control assembly | Climate panel, temperature regulation, inlet/mode/mix servo control and sensor inputs. Compressor request, engine response and some transmission-related signals have separate wires. Preserve the original A/C amplifier. |
| Theft deterrent ECU | Security and immobilizer-related communication and warning functions. Retain factory security modules and key registration. |
| Engine ECU | Engine and transmission status exchanged with the body network plus separate engine, HVAC, transmission and gauge circuits. Replacing engine management requires identifying each needed signal. |
| Power window master | Driver window control, master switches and lock/window-related connections. Other window motors and switches have direct wiring; the MPX3/TX link is a distinct connection. |

This inventory describes diagram-connected modules and their local functions. It is not a decoded list of every message. Equipment-specific systems such as audio, navigation or additional security modules require their own diagrams and may use other buses. ABS/TRAC wheel pickups and engine/traction signals are separately wired, as described in the [traction guide](traction-control.md).

## What to measure

Capture each segment with the original system intact. Record ignition state, door/lock changes, window commands, HVAC settings, engine speed and coolant temperature. Separate hardwired signals from decoded messages. Log actual ECU responses and failure behavior before replacing any module.

## Offline source copies

[Complete source archive index](../../references/source-archive/README.md)
