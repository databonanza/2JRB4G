# 2J — Lexus IS300

Factory wiring and standalone ECU integration notes for the first-generation Lexus IS300. Guides separate the 2001 and later harnesses. Start with the diagram matching your vehicle.

## Guides

### Engine and transmission

| Topic | 2001 | 2002–2005 |
|---|---|---|
| A650E automatic | [Control and pins](docs/2001/a650e-control.md) | [Control and pins](docs/2002-2005/a650e-control.md) |
| VVT-i | [Cam control](docs/2001/vvt-i-control.md) | [Cam control](docs/2002-2005/vvt-i-control.md) |
| ETCS-i throttle | [DBW control](docs/2001/etcs-i-control.md) | [DBW control](docs/2002-2005/etcs-i-control.md) |
| Traction | [Wheel-speed wiring](docs/2001/traction-control.md) | [Wheel-speed wiring](docs/2002-2005/traction-control.md) |

### Body and HVAC

| Topic | 2001 | 2002–2005 |
|---|---|---|
| HVAC | [A/C control](docs/2001/hvac-control.md) | [A/C control](docs/2002-2005/hvac-control.md) |
| MPX network | [Network map](docs/2001/mpx-network.md) | [Network map](docs/2002-2005/mpx-network.md) |
| MPX to CAN | [Gateway design](docs/2001/mpx-can-gateway.md) | [Gateway design](docs/2002-2005/mpx-can-gateway.md) |
| All4Swap-style interface | [Device analysis](docs/2001/all4swap-style-interface.md) | [Device analysis](docs/2002-2005/all4swap-style-interface.md) |
| Stock ECU removal | [Replacement plan](docs/2001/stock-ecu-replacement.md) | [Replacement plan](docs/2002-2005/stock-ecu-replacement.md) |

The A/C amplifier controls cabin climate. The engine ECU participates in compressor permission through ACMG and handles engine load response. Preserve pressure and compressor-lock protection.

[A650E controller development roadmap](docs/a650e-controller-development.md) covers hardware, harness wiring, firmware, factory characterization and validation.

## A650E transmission pins

Factory engine ECU terminals for automatic vehicles. The later column follows the **2002 EWD451U**. Verify 2003–2005 against the exact year and ECU. Paired pins are listed in + / − order.

| Signal | 2001 | 2002 reference |
|---|---|---|
| S1 | E5-1 | E6-19 |
| S2 | E5-2 | E6-18 |
| S3 | E5-3 | E6-17 |
| S4 | E5-6 | E6-16 |
| SLN+ / SLN− | E5-8 / E5-14 | E6-13 / E6-12 |
| SLT+ / SLT− | E5-9 / E5-15 | E6-35 / E6-34 |
| SLU+ / SLU− | E5-7 / E5-13 | E6-11 / E6-10 |
| NC0+ / NC0− | E5-4 / E5-10 | E6-21 / E6-20 |
| SP2+ / SP2− | E5-5 / E5-11 | E6-23 / E6-22 |
| OIL | E6-17 | E6-27 |

Pro128 documentation lists switch-logic transmission control and excludes linear transmission solenoids. The A650E uses three linear solenoids. See the [2001](docs/2001/a650e-control.md) and [later](docs/2002-2005/a650e-control.md) guides for controller requirements.

## Other wiring differences

| Circuit | 2001 | 2002 reference |
|---|---|---|
| Engine MPX2 / MPX1 | E4-27 / E4-28 | E4-20 / E4-21 |
| A/C intermediate path | IA1-16 | IA3-1 |
| Body MPX1 / MPX2 | B6-7 / B6-5 | B6-7 / B6-5 |
| Window master link | B6-6 to P9-18 | B6-6 to P9-18 |
| Front LH ABS pickup | A16 / A15 | S15-28 / S15-27 |
| Front RH ABS pickup | A14 / A13 | S15-13 / S15-12 |
| Rear LH ABS pickup | B19 / B20 | S16-22 / S16-23 |
| Rear RH ABS pickup | B11 / B12 | S16-16 / S16-15 |
| A/C relay control ACMG | E4-13 | E3-16 |

Pickup pairs show positive / negative. Verify connector orientation, equipment and market before probing. Factory ECU terminals differ from ProEFI harness numbering.

## Factory diagrams and references

- [2001 EWD413U](references/2001_IS300_Wiring_Diagram.pdf)
- [2002 EWD451U](references/archives/is300-2002-2005-ewd451u.pdf)
- [2004 EWD545U](references/archives/is300-2004-ewd545u.pdf)
- [Complete source archive](references/source-archive/README.md)
- [Earlier reference index](references/archives/README.md)

## ProEFI 2JZ material

- [Lexus IS300 ProEFI package and pinout](references/proefi/Lexus-IS300/README.md)
- [2J VVT package](references/proefi/Lexus-IS300/AAHDSA_2JVVTBase.zip)
- [Shared ProEFI software and ECU build instructions](../shared/proefi/README.md)

These are engineering notes. Gateway firmware, controller compatibility and full factory feature retention remain unvalidated. Confirm electrical levels and safety interlocks before connecting equipment.

## Offline source copies

[Complete source archive index](references/source-archive/README.md)
