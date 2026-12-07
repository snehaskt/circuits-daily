# Day 02: Inverting Op-Amp Amplifier

**Category:** Analog, op-amp

## What it does
Amplifies a signal and inverts it. The gain is set only by two resistors, so it is precise and does not depend on the op-amp's internal gain.

## Circuit
- **Op-amp:** very high-gain differential amplifier
- **Rin:** input resistor, from Vin to the inverting (-) input
- **Rf:** feedback resistor, from the output back to the (-) input
- **Non-inverting (+) input:** connected to ground

| Part | Value |
|---|---|
| Rin | 10 kOhm |
| Rf | 100 kOhm |
| Supply | +/-12 V |

![Circuit](circuit/circuit.png)

## How it works (negative feedback)
1. The op-amp has huge gain, so with feedback it adjusts its output until the two inputs are at almost the same voltage.
2. The (+) input is at 0 V, so the (-) input is also held at about 0 V. This is the **virtual ground**.
3. The input current is `Iin = Vin / Rin`.
4. The op-amp inputs draw almost no current, so all of Iin flows through Rf.
5. The output is `Vout = 0 - Iin * Rf`.

## Key formulas
```
Av   = -Rf / Rin
Vout = -(Rf / Rin) * Vin
Zin  = Rin (approximately)
```

## Worked example
Rin = 10k, Rf = 100k, Vin = 0.5 V
- Av = -100k / 10k = **-10**
- Iin = 0.5 V / 10k = **50 uA**
- Vout = -50 uA x 100k = **-5 V**

## Limit
Vout cannot go beyond the supply rails. With +/-12 V supplies it clips at about +/-10.5 to 11 V in practice. With a gain of 10, an input above about 1 V clips.

## Comparison with Day 01

| | CE amplifier | Inverting op-amp |
|---|---|---|
| Gain set by | RC, re (depends on IC, beta, temperature) | Rf / Rin only |
| Precision | Low | High |
| Biasing | R1, R2, RE needed | None needed |
| Supply | Single (12 V) | Usually dual (+/-12 V) |

## Applications
Audio mixers (summing several inputs), sensor signal conditioning, active filters, current-to-voltage converters such as photodiode amplifiers.

## Exercise
Rin = 5 kOhm, Rf = 20 kOhm.
1. What is the gain?
2. What is Vout for Vin = 1 V?
3. Roughly what Vin starts to clip with +/-12 V rails (ideal limit)?

**My answers:**
1. Gain = -Rf / Rin = -20k / 5k = **-4** (a ratio, no unit, negative sign for inversion)
2. Vout = -4 x 1 V = **-4 V**
3. Ideal clipping input = 12 V / 4 = **3 V** (about 2.6 to 2.7 V with a real op-amp)

## Simulation
CircuitJS settings: Rin = 10k, Rf = 100k, 0.5 V peak sine at 1 kHz. Then raise the input to 1.5 V and watch the output clip at the rails.

![Vin and Vout](simulation/vin-vout.png)

| Quantity | Calculated | Simulated |
|---|---|---|
| Gain | -10 | |
| Vout peak (0.5 V in) | -5 V | |
| Clipping level | about 10.5 V | |

Simulation link: (paste CircuitJS link)
