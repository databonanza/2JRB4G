# Pro128 traction control — 2001 IS300

The IS300 is rear-wheel drive. Compare rear (driven) and front (non-driven) wheel speed. The factory ABS/traction ECU receives the four wheel pickups directly. Pro128 differential-speed traction control is documented by ProEFI. The Supra installation guide describes its own harness and vehicle.

## Factory pickup access

Use a reversible breakout at the ABS and Traction ECU. The following are terminal labels in the 2001 EWD413U diagram, printed page 16 (PDF page 23). A/B are connector letters in that diagram. Verify physical connector identification and terminal viewing direction before probing.

| Wheel | Positive terminal / color | Negative terminal / color |
|---|---|---|
| Front LH | A16 FL+ / LG | A15 FL− / V |
| Front RH | A14 FR+ / O | A13 FR− / B |
| Rear LH | B19 RL+ / R | B20 RL− / L |
| Rear RH | B11 RR+ / W | B12 RR− / B |

LG light green, V violet, O orange, B black, R red, L blue, W white. Confirm colors against the car and the diagram. Left/right are from the driver's forward-facing perspective.

## Interface

Keep all factory pickup pairs, ABS ECU, relays and hydraulic actuator connected. A passive magnetic pickup produces a floating AC signal. Do not ground either pickup lead or join different pickup returns. A tap can load or distort the ABS signal.

A conservative design uses a high-impedance differential VR conditioner on each selected pair, designed and validated for parallel connection to the ABS circuit. Route its compatible logic outputs to verified Pro128 speed inputs. Alternatively use independent wheel sensors. Confirm the actual Pro128 input circuit, allowed voltage, reference and minimum frequency with ProEFI before choosing the conditioner. Do not assume a generic Hall input accepts raw VR.

| Pro128 guide terminal | Guide function | IS300 candidate |
|---|---|---|
| J1 A01 | Driven speed | Rear LH B19/B20 through compatible interface |
| J1 A12 | Non-driven speed | Front LH A16/A15 through compatible interface |
| J1 A32 | Speed return | Verify hardware reference with ProEFI; do not connect to both VR negatives |
| J1 C11 | Traction switch | Optional; verify input polarity and interface to factory switch |

These ProEFI pin assignments come from the Supra guide and require confirmation against the installed harness and ECU revision. If using conditioned outputs, connect their signal reference only as specified by the interface and ECU manufacturers. The stock TRAC OFF switch T7 connects to ABS ECU C26 (CSW), via L-G-R, and ground through the switch circuit. Avoid adding an ECU pull-up to the live factory switch circuit without verifying compatibility; use an isolated interface if needed. ProEFI indicator outputs require separate electrical verification.

## Commissioning

1. With power off, inspect and continuity-check the breakout. Scope the original signal with a suitable differential probe, then with the interface connected. Confirm no ABS faults and no material signal degradation.
2. Configure input type, pulses per revolution and actual tire rolling circumference. Verify tooth count for the installed rings. Compare all logged speeds at low speed on a suitable test facility.
3. Initially log with torque intervention disabled. Check sensor dropout, low-speed behavior and speed ratio during turns.
4. Resolve interaction with factory TRAC and throttle control before enabling ProEFI intervention. Factory TRC+/TRC− are engine-control communications, not generic wheel-speed outputs. Retain ABS and check diagnostic codes. Have a qualified tuner validate intervention on a closed course or suitable dyno.
5. The stock TRAC OFF button does not automatically disable ProEFI traction control. Verify switch behavior and warning indications independently.

## Sources

- [Factory diagram](../../references/2001_IS300_Wiring_Diagram.pdf), PDF page 23.
- [Supra ProEFI installation guide](https://www.diyauto.com/manufacturers/toyota/generations/supra-a80/diys/proefi-install-guide-by-josh-s) — J1 assignments and original installation approach.
- [ProEFI Pro128 specifications](https://proefi.com/product/pro128-ecu/) — differential wheel-speed capability.

## Offline source copies

- [proefi-pro128.html](../../references/archives/proefi-pro128.html) — archived.
- [www-diyauto-com-proefi-install-guide-by-josh-s-ddb25690.html](../../references/source-archive/www-diyauto-com-proefi-install-guide-by-josh-s-ddb25690.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
