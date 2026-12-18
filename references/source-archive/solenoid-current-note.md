# Solenoid current measurement

Original engineering notes for the A650E controller project. The Analog Devices article linked in the manifest could not be downloaded.

Proportional valves respond to coil current. PWM duty alone can vary in effect as coil resistance and supply voltage change. Measure current through a suitable shunt and amplifier, account for recirculation current and validate the closed-loop response across temperature and supply conditions.

The locally saved [TI reference-design page](www-ti-com-TIDA-01506-54670cfd.html) describes an automotive proportional-solenoid current-sensing example. Verify the actual driver topology and component limits before selecting a circuit.
