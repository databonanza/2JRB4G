# Proposed MPX to CAN gateway

## Architecture

BEAN is a Toyota/Lexus body serial network. CAN is a different protocol and physical layer. A gateway needs a BEAN interface, a microcontroller with suitable timing capture, and a CAN controller plus automotive CAN transceiver. The gateway translates selected messages and maintains the original network's expected behavior.

    Factory MPX segment <-> protected BEAN transceiver <-> MCU
                                                           |
                                                   CAN controller
                                                           |
                                                   CAN transceiver
                                                           |
                                                    Pro128 CAN

Keep factory body, A/C, meter and security modules connected. Begin with a listen-only MPX tap. All4Swap's [wiring manual](https://all4swap.com/images/man_en/u707_mpx_altezza_110_en.png) describes internally connected stock ECU MPX terminals. Verify this on the 2001 ECU before selecting a single-port or active two-port design. The MPX3 window link may require a separate interface. See the [device analysis](all4swap-style-interface.md).

## Hardware

- Automotive fused switched supply, reverse-polarity and load-dump protection, regulated supply, brownout handling and watchdog. Verify sleep current and ignition-off behavior.
- An automotive-rated BEAN transceiver or tested discrete interface with input protection. Review the example circuit in [BeanMPX](https://github.com/fiztech-code/BeanMPX). Measure actual voltage levels and idle state first. Never connect vehicle MPX directly to MCU GPIO or a CAN transceiver.
- MCU with timer capture and precise transmit timing. Choose sufficient independent channels for any segments that must be bridged.
- CAN controller and transceiver matched to the Pro128 bus configuration. Use twisted CAN-H/CAN-L and verify termination at the two physical ends. With power off, a conventionally terminated two-end bus measures approximately 60 ohms across H/L. Do not add a terminator without checking the existing bus.
- Use a removable harness and protected test points. Keep wiring away from SRS circuits. Verify grounding and avoid adding load to OEM lines.

## Firmware and mapping

1. Capture raw MPX edges using a protected interface and logic analyzer. Determine timing, framing, arbitration, checksums, addressing and required periodic traffic from measurements.
2. Decode frames into timestamped signals. Validate integrity and reject malformed or stale data.
3. Map selected signals to CAN frames accepted by the installed Pro128 firmware. Obtain supported receive/transmit definitions, bit rate, IDs, byte order, scaling and configurable channels from ProEFI or its dealer. Arbitrary CAN frames may be ignored by the ECU.
4. Where supported, translate ProEFI engine data back into the factory messages expected by the meter and A/C. Handle message timing, counters, checksums and timeouts. Avoid duplicate transmitters for the same message.
5. Default to passive monitoring. Enable transmission only after bench validation. On faults, stop transmitting or use verified safe fallback behavior. Never synthesize security authorization or interfere with ABS or airbag systems.

## Candidate signals

| Data | Direction | Notes |
|---|---|---|
| RPM, speed | ProEFI to meter | Check dedicated pulse inputs first; may require protected pulse drivers and calibration. |
| Coolant temperature | ProEFI to meter | Confirm whether the 2001 US meter expects an MPX value and its scaling. |
| Fuel level | Sender/body to meter | Factory sender wiring exists. Preserve original path. |
| Gear, cruise, warning status | Engine/body to meter | Some are hardwired. Identify each path and equipment variant. |
| A/C request and permission | A/C to engine and back | Separate wired signals exist. Implement compressor protection and engine idle/load response with verified interfaces. |
| Door, lock, lighting, window state | Body modules | Preserve OEM operation locally. Export only verified status if desired. |

The [IS200 dash project](https://www.ddzheng.cc/?p=1355) provides example message IDs for a different cluster. Its IDs are research leads and require validation on the 2001 US IS300. The [Toyota MPX code notes](https://github.com/specadmin/toyota-mpx/blob/master/MPX-codes.md) are another starting point.

## Validation

Bench-test with original modules and current-limited power. First compare passive captures against controlled actions. Validate CAN frames on an isolated bus, then test a single noncritical display function. Check OEM diagnostic codes, wake/sleep, HVAC safety, windows and locks after each change. Test missing messages and power cycling. Retain a rollback harness. Full feature retention requires a verified per-signal map and vehicle testing.

## References

- [Factory EWD413U](../../references/2001_IS300_Wiring_Diagram.pdf)
- [ProEFI Pro128 specifications](https://proefi.com/product/pro128-ecu/)
- [BeanMPX implementation](https://github.com/fiztech-code/BeanMPX)
- [SAE BEAN overview](https://saemobilus.sae.org/papers/body-electronics-area-network-bean-970297)

## Offline source copies

- [all4swap-u707.png](../../references/archives/all4swap-u707.png) — archived.
- [beanmpx-master.zip](../../references/archives/beanmpx-master.zip) — archived.
- [toyota-mpx-codes.md](../../references/source-archive/toyota-mpx-codes.md) — archived.
- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.
- [saemobilus-sae-org-body-electronics-area-network-bean-970297-369d3e84.html](../../references/source-archive/saemobilus-sae-org-body-electronics-area-network-bean-970297-369d3e84.html) — archived.
- [www-ddzheng-cc-677dc7dc.html](../../references/source-archive/www-ddzheng-cc-677dc7dc.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
