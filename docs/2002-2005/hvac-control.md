# Factory HVAC control — 2002–2005

Assignments below follow the 2002 EWD451U. Confirm 2003–2005 against the exact model-year diagram, ECU part number and equipment. The [2004 EWD545U](../../references/archives/is300-2004-ewd545u.pdf) is also available.

## Who controls what

The A/C control assembly (A/C amplifier) manages cabin temperature, blower demand, air inlet, air mix and outlet mode. It uses cabin, ambient, evaporator and solar inputs as equipped, plus engine speed and coolant temperature information. The engine ECU participates in compressor permission and engine load response. Preserve the A/C amplifier and its sensors and servos when replacing the engine ECU.

The amplifier requests compressor operation through the multiplex system. The engine ECU controls the A/C compressor relay through ACMG. The relay supplies the compressor magnetic clutch circuit. The compressor lock sensor and refrigerant pressure protection must remain functional. Check the exact relay and pressure-switch path in the EWD.

## Wiring

| Connection | Factory reference |
|---|---|
| Engine ECU ACMG, relay control | E3-16 |
| Engine ECU MPX paths | E4-21 (MPX1, blue, toward A/C through IA3-1) and E4-20 (MPX2, orange, toward body ECU) |

The factory system description shows ACMG switching the relay on the low side. Verify voltage and polarity with the correct diagram and a high-impedance meter. MPX is a single-wire communication interface. It is not CAN-H/CAN-L. See the [network map](mpx-network.md) and [factory EWD](../../references/archives/is300-2002-2005-ewd451u.pdf).

## Operating sequence and diagnostics

1. The driver selects temperature, mode or defrost at the A/C panel. The amplifier positions the air-mix, inlet and outlet servos and commands blower operation.
2. When cooling is needed, the amplifier communicates its compressor request. The engine ECU evaluates the request and switches the ACMG relay path when permitted.
3. Compressor speed is monitored against engine speed. A detected lock or abnormal speed relationship can stop compressor operation. Refrigerant pressure protection can also inhibit it.
4. Engine load changes when the clutch engages. A standalone calibration should provide idle compensation and account for compressor cutout during unsuitable engine conditions.

Factory diagnostics include B1422 for the compressor lock sensor circuit and B1423 for the pressure switch circuit. Consult the applicable repair manual for test conditions. A flashing A/C indicator can accompany a fault. Check the belt, sensor wiring and pressure system before diagnosing a missing multiplex message.



Keep cabin controls, servo wiring, pressure protection, lock detection and factory relay wiring intact. Capture MPX with the stock ECU while switching A/C on and off. Identify the request, permission and engine-state messages and their timing before implementing a gateway. Determine which signals are hardwired on the actual car.

Provide the ProEFI with a validated A/C request input and configure idle torque compensation and compressor cutout conditions if supported. Use a protected relay driver for ACMG only after verifying polarity, interlocks and current. Do not force the clutch on or bypass pressure/lock protection. Coordinate condenser fan operation and coolant overtemperature behavior with the original fan circuits.

Test A/C off/on, idle recovery, blower and temperature modes, defrost, compressor cycling, fan response and fault shutdown against a stock baseline. Refrigerant-system work requires appropriate equipment and training.

## Sources

- [EWD451U (2002 reference)](../../references/archives/is300-2002-2005-ewd451u.pdf) — automatic air conditioning and engine control sections.
- [Factory compressor magnetic clutch circuit description](https://charm.li/Lexus/2004/IS%20300%20L6-3.0L%20%282JZ-GE%29/Repair%20and%20Diagnosis/Heating%20and%20Air%20Conditioning/Testing%20and%20Inspection/Component%20Tests%20and%20General%20Diagnostics/Compressor%20Magnetic%20Clutch%20Circuit/)
- [2002 factory HVAC description](https://charm.li/Lexus/2002/IS%20300%20L6-3.0L%20%282JZ-GE%29/Repair%20and%20Diagnosis/Heating%20and%20Air%20Conditioning/Description%20and%20Operation/)

[Factory A/C diagnostic reference](https://lexus.solar3.eu/rm/rm870e/m_di_0629.pdf) · [Compressor lock diagnosis](https://charm.li/Lexus/2005/IS%20300%20L6-3.0L%20%282JZ-GE%29/Repair%20and%20Diagnosis/A%20L%20L%20%20Diagnostic%20Trouble%20Codes%20%28%20DTC%20%29/Testing%20and%20Inspection/B%20Code%20Charts/B1422/)

## Offline source copies

- [charm-li-Description-and-Operation-72ea2b91.html](../../references/source-archive/charm-li-Description-and-Operation-72ea2b91.html) — archived.
- [charm-li-Compressor-Magnetic-Clutch-Circuit-9aab76d3.html](../../references/source-archive/charm-li-Compressor-Magnetic-Clutch-Circuit-9aab76d3.html) — archived.
- [charm-li-B1422-365550e9.html](../../references/source-archive/charm-li-B1422-365550e9.html) — archived.
- [is300-rm870e-air-conditioning.pdf](../../references/source-archive/is300-rm870e-air-conditioning.pdf) — related chapter.

[Complete source archive index](../../references/source-archive/README.md)
