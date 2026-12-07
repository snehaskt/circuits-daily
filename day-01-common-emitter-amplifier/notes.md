# Day 01: Common-Emitter Amplifier (Voltage-Divider Bias)

**Category:** Analog, BJT amplifier

## What it does
Amplifies a small AC signal. The output is an **inverted**, larger copy of the input (180 degree phase shift). Used in audio preamps, sensor front ends and RF stages.

## Circuit (NPN)
- **R1, R2:** voltage divider, sets the DC base voltage
- **RC:** collector resistor, turns collector current into output voltage
- **RE:** emitter resistor, stabilises the DC bias (negative feedback)
- **CE:** emitter bypass capacitor, shorts RE for AC so the gain stays high
- **Cin, Cout:** coupling capacitors, block DC and pass the AC signal

Component values used:

| Part | Value |
|---|---|
| Vcc | 12 V |
| R1 | 47 kOhm |
| R2 | 10 kOhm |
| RC | 2.2 kOhm |
| RE | 1 kOhm |
| Cin | 10 uF |
| Cout | 1 uF |
| CE | 470 uF |
| Transistor | NPN, beta = 100 |

![Circuit](circuit/circuit.png)

## How it works
1. **DC bias:** R1 and R2 set a steady base voltage (about 2.1 V). The transistor conducts a steady current. This resting point is the **Q-point**.
2. **Signal in:** Cin passes the AC signal onto the base. The signal rides on top of the DC level and swings above and below it.
3. **Current gain:** a small change in base current changes the collector current by a factor of beta.
4. **Voltage gain:** the changing collector current produces a changing voltage across RC. When IC rises, VC falls, so the output is inverted.
5. **RE and CE:** RE stabilises the Q-point. If IC rises, VE rises, VBE falls, and IC is pulled back. CE bypasses RE for AC so the gain is not reduced.
6. **Cout** removes the DC level and passes only the amplified signal to Vout.

## Key formulas
```
Vth = Vcc * R2 / (R1 + R2)
Rth = R1 || R2
IB  = (Vth - VBE) / (Rth + (beta + 1) * RE)      VBE = 0.7 V
IC  = beta * IB          IE = (beta + 1) * IB
VC  = Vcc - IC * RC
VE  = IE * RE
VCE = VC - VE
re  = 25 mV / IE
Av (RE bypassed)   = -RC / re
Av (RE unbypassed) = -RC / (re + RE)
```

## Worked example
- Vth = 12 x 10 / 57 = **2.11 V**
- Rth = 47k || 10k = **8.25 kOhm**
- IB = (2.11 - 0.7) / (8.25k + 101 x 1k) = **12.9 uA**
- IC = **1.29 mA**, IE = **1.30 mA**
- VE = **1.30 V**, VC = 12 - 1.29 mA x 2.2k = **9.17 V**
- VCE = **7.87 V** (active region)
- re = 25 mV / 1.30 mA = **19.2 Ohm**
- Gain with CE = -2200 / 19.2 = **-114**
- Gain without CE = -2200 / 1019 = **-2.2**

Voltage check along the path: RC 2.8 V + VCE 7.9 V + RE 1.3 V = 12 V.

## Choosing the capacitors
Each capacitor forms a high-pass filter: `C = 1 / (2 * pi * R * f)`, using f = 20 Hz.

| Capacitor | Resistance seen | Calculated | Chosen |
|---|---|---|---|
| Cin | about 1.56 kOhm (R1 \|\| R2 \|\| beta*re) | 5 uF | 10 uF |
| Cout | about 12 kOhm (RC + 10k load) | 0.7 uF | 1 uF |
| CE | re = about 19 Ohm | 420 uF | 470 uF |

Electrolytic capacitors, rated 16 V or more. Mind the polarity: + toward the higher DC voltage.

## Key takeaways
- Bias first, then think about AC gain.
- Vcc stays fixed at 12 V. The collector sits at about 9.2 V with **no signal**; the signal makes it swing around 9.2 V.
- Vin and Vcc never connect directly. The collector holds DC + amplified AC added together (superposition). Cout removes the DC.
- Aim for VCE around Vcc/2 for the largest symmetric swing.
- Energy comes from Vcc. Vin is only the control signal.

## Doubts and clarifications
- **Is Vcc the input?** No. Vcc is the DC power supply. The input is the small AC signal Vin.
- **Does the transistor turn on by "breakdown"?** No. It conducts when the base-emitter junction is forward biased (about 0.7 V). Breakdown is damage.
- **Is this a switch?** No. A switch runs fully off or fully on. This circuit stays in the active region and amplifies (see Day 03 for the switch).
- **Does the signal "cross" 2.1 V?** No. The base is already at 2.1 V from the divider. The signal rides on top of it.
- **Which voltage goes from collector to emitter?** Current flows (IC), and there is a voltage across the transistor, VCE, about 7.9 V.
- **Does Vin turn Vcc into 9.2 V?** No. The 9.2 V comes from the DC bias alone. Vin only makes VC swing around it.

## Exercise
Change RE to 1.5 kOhm (everything else the same).
1. Find the new IC and VCE.
2. Find the new gain with the bypass capacitor.
3. Is the transistor still in the active region?

**My answers:**

(fill in)

## Simulation
CircuitJS settings: 10 mV peak sine, 1 kHz, load 10 kOhm at the output.

![Vin and Vout](simulation/vin-vout.png)

| Quantity | Calculated | Simulated |
|---|---|---|
| VB | 2.1 V | |
| VC | 9.2 V | |
| VE | 1.3 V | |
| Gain | -114 | |

Simulation link: (paste CircuitJS link)
