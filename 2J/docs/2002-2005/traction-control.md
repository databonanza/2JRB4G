# Pro128 traction control — 2002–2005 IS300

The following candidate pickup terminals are from the 2002 EWD451U, PDF page 28. Verify against the actual year and ABS/VSC equipment. The 2001 pin table does not apply.

| Wheel | Positive | Negative |
|---|---|---|
| Front LH | S15-28 / FL+ / LG | S15-27 / FL− / V |
| Front RH | S15-13 / FR+ / O | S15-12 / FR− / B |
| Rear LH | S16-22 / RL+ / R | S16-23 / RL− / L |
| Rear RH | S16-16 / RR+ / GR | S16-15 / RR− / B |

S15 and S16 are skid control ECU connectors A and B in this diagram. LG light green, V violet, O orange, B black, R red, L blue, GR gray. Confirm colors and cavity orientation before making a breakout.

## Interface and setup

Keep the skid control ECU and ABS actuator connected. These are floating magnetic pickup pairs. Do not ground or combine the negative leads. Use a validated high-impedance differential VR interface for parallel taps, or independent sensors. Confirm Pro128 speed-input voltage and reference specifications with ProEFI before selecting the interface.

The [Supra guide](https://www.diyauto.com/manufacturers/toyota/generations/supra-a80/diys/proefi-install-guide-by-josh-s) identifies J1 A01 as driven speed, A12 as non-driven speed and A32 as speed return. Verify the installed harness and input circuitry. Feed conditioned rear and front signals to the appropriate inputs. A32 must follow the interface reference specification.

Log speeds with intervention disabled. Verify tire circumference, tooth count, low-speed signal quality and ABS diagnostics. Resolve stock TRAC interaction before enabling torque intervention. Have a qualified tuner validate the system on a suitable test facility.

## Offline source copies

- [www-diyauto-com-proefi-install-guide-by-josh-s-ddb25690.html](../../references/source-archive/www-diyauto-com-proefi-install-guide-by-josh-s-ddb25690.html) — archived.

[Complete source archive index](../../references/source-archive/README.md)
