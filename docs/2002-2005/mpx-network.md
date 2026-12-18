# Factory MPX network — 2002–2005 IS300

Use the [2002–2005 wiring reference](https://www.2jzgarage.com/wp-content/uploads/2013/04/2002_to_2005_Wiring_Diagram.pdf). The downloaded file is labeled EWD451U (2002). Confirm the year-specific EWD and equipment for 2003–2005 before applying terminal assignments. The [2004 EWD545U](https://bee-mfg.com/wp-content/uploads/2023/01/IS300-wiring-diagrams-2004.pdf) is an additional reference.

## Candidate paths

EWD451U PDF page 12 shows the following paths. Connector IDs and terminal views must be checked on the actual vehicle.

| Segment | Endpoints | Color |
|---|---|---|
| Body to engine | Body ECU B6-7 MPX1 to engine ECU E4-20 MPX2 via 1G-1 | O |
| Engine to A/C | Engine ECU E4-21 MPX1 to A/C A12-1 MPX− via IA3-1 | L |
| A/C to meter | A/C A13-8 MPX+ to meter C9-21 MPX− | O |
| Meter to theft deterrent | Meter C9-20 MPX+ to T6-8 MPX2 | L |
| Theft deterrent to body | T6-7 MPX1 to B6-5 MPX2 | O |
| Window master | B6-6 MPX3 to P9-18 TX via 1B-10 | Y-R |

O is orange, L is blue, Y-R is yellow/red. MPX labels identify single-wire connections and do not establish CAN-H/CAN-L. Verify continuity and traffic with the original ECU disconnected and connected as appropriate. The commercial interface manual describes internally connected ECU MPX ports. Confirm this on the actual ECU before choosing a single-port gateway.

## Functions

The body ECU handles locks, courtesy lighting and body inputs. The window master and individual window switches/motors retain direct connections. The combination meter displays engine and body status, with some dedicated pulse, sender and warning circuits. The A/C assembly controls climate servos and reads sensors. The theft deterrent ECU participates in security communication. The engine ECU also handles separate engine, transmission and A/C circuits.

See PDF pages 12–15 for the multiplex/body section and 34–35 for the meter. These paths describe wiring, and do not identify every message or equipment variation.

## Offline source copies

- [is300-2004-ewd545u.pdf](../../references/archives/is300-2004-ewd545u.pdf) — archived.
- [is300-2002-2005-ewd451u.pdf](../../references/archives/is300-2002-2005-ewd451u.pdf) — archived.

[Complete source archive index](../../references/source-archive/README.md)
