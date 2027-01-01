# Low-Dropout Regulator (1.8 V to 1.2 V, 50 mA) in LTspice

An LDO built from a 5T OTA error amplifier, a PMOS pass transistor and a resistive feedback divider.
Simulated in LTspice with simple Level-1 MOSFET models (not a foundry PDK).

![Schematic](schematic.png)

## Design

| Device | Role | W / L |
|---|---|---|
| M1, M2 | NMOS input pair | 15u / 1u |
| M3, M4 | PMOS current mirror load | 42u / 1u |
| M5, M6 | NMOS tail current mirror (100 uA) | 50u / 1u |
| MP | PMOS pass transistor | 2000u / 0.18u |

Vref = 0.8 V, R1 = 40k, R2 = 80k, Cout = 1 uF (ESR 0.2 ohm), Cgs = 3 pF, Cgd = 0.7 pF

## Results

| Parameter | Value |
|---|---|
| Output voltage | about 1.2 V |
| Load regulation (0.1 to 50 mA) | 0.21 mV/mA |
| Dropout voltage at 50 mA | about 140 mV |
| Phase margin (0.1 to 50 mA) | 80 to 88 degrees |
| Load step, 1 to 50 mA in 1 us | about 11 mV total dip, no ringing |
| PSRR at 10 mA | 68 dB up to 1 kHz, 59 dB at 100 kHz, minimum 45 dB near 1 MHz |

### Load regulation
![Load regulation](load_regulation.png)

### Dropout
![Dropout](dropout.png)

### Loop gain and phase
Solid lines show gain (left axis) and dotted lines show phase (right axis).
Phase margin = 180 + phase at the frequency where gain is 0 dB.

| Colour | Load current | Unity-gain frequency | Phase margin |
|---|---|---|---|
| Green | 0.1 mA | 68 kHz | 88 deg |
| Blue | 1 mA | 200 kHz | 84 deg |
| Red | 10 mA | 560 kHz | 80 deg |
| Cyan | 50 mA | 1.1 MHz | 81 deg |

![Loop gain](loop_gain.png)

### Load transient
![Load transient](load_transient.png)

### PSRR
![PSRR](psrr.png)

## Files

| File | Simulation |
|---|---|
| 1_load_regulation.cir | Load regulation |
| 2_dropout.cir | Dropout |
| 3_loop_gain.cir | Loop gain and phase margin |
| 4_load_transient.cir | Load transient |
| 5_psrr.cir | PSRR |

Open any `.cir` file in LTspice and click Run.
