# Day 04: Bridge Rectifier with Filter Capacitor

**Category:** Power electronics (AC to DC)

## What it does
Converts AC into DC. Four diodes make both halves of the AC wave push current the same way through the load. A capacitor then smooths the output.

## Circuit
- **AC source:** transformer secondary, 9 Vrms, 50 Hz, connected across the left and right corners of the bridge
- **D1 to D4:** diode bridge, for example 1N4007
- **C:** filter capacitor, 1000 uF electrolytic
- **RL:** load, 220 Ohm
- The DC output is taken from the top (+) and bottom (ground) corners

![Circuit](circuit/circuit.png)

## How it works

| Half cycle | Conducting diodes | Path |
|---|---|---|
| Left terminal positive | D1 and D4 | source -> D1 -> top -> load -> bottom -> D4 -> source |
| Right terminal positive | D2 and D3 | source -> D2 -> top -> load -> bottom -> D3 -> source |

In both cases the current goes top to bottom through the load, so the load always sees the same polarity. Two diodes conduct at a time, so 2 x 0.7 V = **1.4 V** is lost.

**Filter capacitor:** without it the output is a series of humps that fall to zero between peaks. The capacitor charges to the peak and supplies the load while the rectified voltage dips. The result is nearly flat DC with a small **ripple**.

## Key formulas
```
Vpeak     = Vrms * sqrt(2)
Vout_peak = Vpeak - 2 * 0.7 V
f_ripple  = 2 * f                 (full-wave: 100 Hz for 50 Hz mains)
Vripple   = I / (2 * f * C)       (peak to peak)
Vdc       = Vout_peak - Vripple / 2
C         = I / (2 * f * Vripple)
```

## Worked example
9 Vrms, 50 Hz, C = 1000 uF, RL = 220 Ohm
- Vpeak = 9 x 1.414 = **12.7 V**
- Vout_peak = 12.7 - 1.4 = **11.3 V**
- I = 11.1 V / 220 = **50 mA**
- Vripple = 0.05 / (2 x 50 x 0.001) = **0.5 V** peak to peak
- Vdc = 11.3 - 0.25 = **11.05 V**

## Choosing parts
- **Diodes:** reverse voltage rating at least Vpeak (12.7 V). 1N4007 (1000 V, 1 A) is the standard choice.
- **Capacitor:** polarised electrolytic, voltage rating well above the output peak. Use 25 V here. Mind the + marking.
- Larger C or smaller load current means less ripple.

## Half-wave vs full-wave

| | Half-wave (1 diode) | Full-wave bridge (4 diodes) |
|---|---|---|
| Uses | positive half only | both halves |
| Ripple frequency | 50 Hz | 100 Hz |
| Ripple for same C | larger | about half |
| Diode drop | 0.7 V | 1.4 V |

## Applications
Wall adapters, phone chargers, bench power supplies, and the front end of any mains-powered device. The unregulated DC usually goes to a voltage regulator such as a 7805.

## Doubts and clarifications
- **Where is Vin connected?** The AC source is the input. It connects across the left and right corners of the diamond. It is drawn in the middle so that no wires cross. Vout is the voltage across the load.

## Exercise
12 Vrms, 50 Hz, RL = 100 Ohm, C = 2200 uF, 0.7 V per diode.
1. Peak voltage at the source?
2. Output peak after the diodes?
3. Estimated load current (output peak / RL)?
4. Ripple, peak to peak?
5. Ripple frequency?
6. Which standard capacitor voltage rating would you pick?

**My answers:**

(fill in)

## Simulation
CircuitJS settings: AC voltage source 12.7 V peak, 50 Hz, four diodes, 1000 uF, 220 Ohm. Run once **without** the capacitor and once **with** it, and save both screenshots.

![Without capacitor](simulation/no-capacitor.png)
![With capacitor](simulation/with-capacitor.png)

| Quantity | Calculated | Simulated |
|---|---|---|
| Output peak | 11.3 V | |
| Ripple (pk-pk) | 0.5 V | |
| Ripple frequency | 100 Hz | |
| Vdc | 11.05 V | |

Simulation link: (paste CircuitJS link)
