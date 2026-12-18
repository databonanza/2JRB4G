# All4Swap-style interface — 2002–2005 IS300

## Scope

This is a proposed Pro128 integration based on EWD451U (2002). The 2004 EWD545U also shows the MPX terminals at E4-20 and E4-21. Verify the exact year, ECU part number, transmission and options before installing. No hardware or firmware has been validated.

[All4Swap](https://all4swap.com/product/is300) advertises RPM conversion, coolant display, fuel gauge/low-fuel behavior, A/C relay control, idle-up and optional fan control. Some functions depend on the replacement ECU. Its [manuals](https://all4swap.com/man) describe MPX-to-MPX and analog/CAN-to-MPX variants.

## Connection plan

At the engine ECU, E4-20 is MPX2 (orange, body side) and E4-21 is MPX1 (blue, A/C side through IA3-1). Check [network map](mpx-network.md) and the physical connector view. The commercial manual reports internal continuity between the two stock ECU MPX ports. Verify continuity and waveform on this ECU before selecting a single protected BEAN interface or active forwarding. Do not connect these wires to CAN-H/L.

## Hardware and firmware

Use an automotive-suitable MCU, protected BEAN interface, CAN controller/transceiver, fused transient-protected supply, watchdog and protected I/O. Add appropriately rated pulse and relay drivers. Confirm Pro128 CAN definitions and electrical input limits. Use a removable harness.

Capture stock MPX traffic and dedicated wires with the original ECU present. Decode framing, integrity checks, timing and message values. Map coolant, warning and other verified signals to Pro128 data. Preserve sender wiring. Verify tach voltage and pulses per revolution. Handle A/C requests and compressor permission with pressure and engine protections. Configure idle compensation in Pro128. Validate fan control and transmission mode logic separately.

Start in listen-only mode, bench-test each signal, then validate in the car with a rollback harness. Check DTCs, sleep current, HVAC safety and missing-data behavior. This converter does not provide complete transmission, cruise, security or ABS control.

## References

- [2002 wiring diagram](https://www.2jzgarage.com/wp-content/uploads/2013/04/2002_to_2005_Wiring_Diagram.pdf)
- [All4Swap analog/CAN manual](https://all4swap.com/images/man_en/c2e_mpx_altezza_110_en.png)
- [BeanMPX research implementation](https://github.com/fiztech-code/BeanMPX)
- [Pro128 specifications](https://proefi.com/product/pro128-ecu/)

## Offline source copies

- [all4swap-can-mpx.png](../../references/archives/all4swap-can-mpx.png) — archived.
- [all4swap-manuals.html](../../references/archives/all4swap-manuals.html) — archived.
- [all4swap-is300.html](../../references/archives/all4swap-is300.html) — archived.
- [beanmpx-master.zip](../../references/archives/beanmpx-master.zip) — archived.
- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.
- [is300-2002-2005-ewd451u.pdf](../../references/archives/is300-2002-2005-ewd451u.pdf) — archived.

[Complete source archive index](../../references/source-archive/README.md)
