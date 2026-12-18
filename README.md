# ProEFI128 Lexus IS300 docs

Reference for integrating a ProEFI Pro128 while retaining factory body electronics and ABS. The 2001 and later harnesses differ. Use the guide for the actual vehicle and verify its ECU part number and connector views.

## Year-specific guides

| Topic | 2001 | 2002–2005 |
|---|---|---|
| MPX wiring | [Network map](docs/2001/mpx-network.md) | [Network map](docs/2002-2005/mpx-network.md) |
| Gateway | [MPX to CAN](docs/2001/mpx-can-gateway.md) | [MPX to CAN](docs/2002-2005/mpx-can-gateway.md) |
| All4Swap analysis | [2001 design](docs/2001/all4swap-style-interface.md) | [Later design](docs/2002-2005/all4swap-style-interface.md) |
| All4Swap analysis | [2001 design](docs/2001/all4swap-style-interface.md) | [Later design](docs/2002-2005/all4swap-style-interface.md) |
| Traction | [Wheel-speed guide](docs/2001/traction-control.md) | [Wheel-speed guide](docs/2002-2005/traction-control.md) |
| ECU removal | [Replacement plan](docs/2001/stock-ecu-replacement.md) | [Replacement plan](docs/2002-2005/stock-ecu-replacement.md) |
| Factory diagram | [EWD413U PDF](references/2001_IS300_Wiring_Diagram.pdf) | [EWD451U PDF](references/archives/is300-2002-2005-ewd451u.pdf) |

## Wiring differences

These are schematic comparisons using EWD413U and EWD451U. The latter is a 2002 diagram distributed as a 2002–2005 reference. Verify 2003–2005 against the year-specific EWD and installed equipment.

| Circuit | 2001 | 2002 reference |
|---|---|---|
| Engine MPX2 | E4-27, orange | E4-20, orange |
| Engine MPX1 | E7-28, blue | E4-21, blue |
| MPX intermediate A/C path | IA1-16 | IA3-1 |
| Body MPX1 / MPX2 | B6-7 / B6-5 | B6-7 / B6-5 |
| Window master link | B6-6 to P9-18 | B6-6 to P9-18 |
| Front LH ABS pickup | ABS ECU A16 / A15 | Skid ECU S15-28 / S15-27 |
| Front RH ABS pickup | A14 / A13 | S15-13 / S15-12 |
| Rear LH ABS pickup | B19 / B20 | S16-22 / S16-23 |
| Rear RH ABS pickup | B11 / B12 | S16-16 / S16-15 |
| A/C control input at engine ECU | E4-13 ACMG | E3-16 ACMG |

Pickup entries show positive / negative terminals. Verify equipment and connector orientation before probing. MPX and ABS pins are unrelated to ProEFI harness pin numbering.

## Offline references

[Archive index](references/archives/README.md) lists local copies, source URLs and checksums. The [2004 EWD545U PDF](references/archives/is300-2004-ewd545u.pdf) provides an additional year-specific reference.

These are engineering notes. Gateway hardware and firmware remain unvalidated. Verify electrical levels, pinouts and Pro128 firmware support before connecting equipment.
