# MPX-to-CAN gateway — 2002–2005 IS300

This design uses the 2002 EWD451U as the starting point. Verify the exact year, ECU part number and equipment. The [2004 EWD545U](../../references/archives/is300-2004-ewd545u.pdf) is also available for comparison.

## Connection plan

The EWD451U engine ECU connector E4 carries MPX2 at pin 20 (orange) and MPX1 at pin 21 (blue). The A/C side passes through IA3-1. See the [network map](mpx-network.md) for endpoints. The 2001 E4-27 and E4-28 assignments do not apply.

With power off and the ECU disconnected, check continuity between the two MPX terminals. Capture traffic on both sides with the original system operating. The [All4Swap manual](../../references/archives/all4swap-u707.png) reports internal continuity on supported stock ECUs. Confirm the topology before selecting a single protected BEAN interface or a two-port design.

Use a removable harness, fused ignition supply, verified ground, transient protection and protected I/O. Connect CAN-H/L only to the CAN transceiver. Confirm Pro128 bitrate, termination and supported message definitions with ProEFI.

## Translation and testing

Capture stock messages and hardwired signals during controlled changes. Decode timing, integrity checks and scaling. Map verified coolant and warning status to cluster messages. Preserve fuel sender wiring, verify tach pulse levels and calibrate RPM. Map A/C request and permission circuits with pressure and compressor protections. Configure idle compensation on the Pro128 where supported.

Start in passive logging mode. Bench-test the gateway and one display function at a time. Verify fault reporting, stale-data behavior, sleep current and HVAC protection. Preserve factory ABS, body and security modules. See the [interface plan](all4swap-style-interface.md) and [ECU replacement checklist](stock-ecu-replacement.md).

Complete factory feature parity remains unverified. Transmission, cruise, electronic throttle and diagnostics require separate validation.

## Offline source copies

[Complete source archive index](../../references/source-archive/README.md)
