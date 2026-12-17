# Day 07: RC Low-Pass Filter

**Category:** Analog, filters (first frequency-dependent circuit)

## What it does
Passes low frequencies and cuts high frequencies, using only a resistor and a capacitor. Used for noise filtering, anti-aliasing, switch debouncing, smoothing PWM into DC and audio tone control.

## Circuit

| Part | Value |
|---|---|
| R (series) | 1.6 kOhm |
| C (to ground) | 0.1 uF |
| Input | sine wave source |

![Circuit](circuit/circuit.png)

Vin goes through R to the output node. C connects the output node to ground. Vout is taken across C.

## How it works
The capacitor's opposition to AC (reactance) is `Xc = 1 / (2 * pi * f * C)` and it falls as frequency rises.
- **Low frequency:** Xc is large compared with R, so most of the signal appears across the capacitor, at Vout.
- **High frequency:** Xc is small, so the capacitor acts almost like a short to ground and Vout drops.

R and C form a voltage divider whose capacitor half shrinks as frequency rises.

## Key formulas
```
Cutoff frequency  fc = 1 / (2 * pi * R * C)
Gain              |Vout/Vin| = 1 / sqrt(1 + (f/fc)^2)
Gain in dB        20 * log10(gain)
Phase             phi = -arctan(f / fc)
Time constant     tau = R * C
```
At fc the gain is **0.707 (-3 dB)** and the phase is **-45 degrees**. Above fc the gain falls at **-20 dB per decade**.

## Worked example (R = 1.6 kOhm, C = 0.1 uF)
- fc = 1 / (2 pi x 1600 x 0.1 uF) = **995 Hz**
- tau = 1.6k x 0.1 uF = **0.16 ms**

| Frequency | Gain | dB | Phase |
|---|---|---|---|
| 100 Hz (0.1 fc) | 0.995 | -0.04 | -5.7 deg |
| 500 Hz | 0.89 | -1.0 | -27 deg |
| 995 Hz (fc) | 0.707 | -3.0 | -45 deg |
| 2 kHz | 0.44 | -7.0 | -64 deg |
| 10 kHz (10 fc) | 0.0995 | -20 | -84 deg |

### Step response (square-wave input)
Vc = Vin x (1 - e^(-t/tau))

| Time | Output reaches |
|---|---|
| 1 tau (0.16 ms) | 63% |
| 2.2 tau (0.35 ms) | 90% (rise time) |
| 5 tau (0.8 ms) | 99% |

## Doubts and clarifications

**Is the frequency fixed?** There are two different frequencies:

| | What it is | Fixed or variable |
|---|---|---|
| Cutoff frequency fc | where the filter starts cutting | **fixed** by R and C |
| Input signal frequency f | the frequency of the source | **variable**, chosen by me |

The filter works at any frequency. What changes is how much of the signal passes. Larger R or C gives a lower fc, smaller R or C a higher fc.

**What range should I test?** From about fc/10 to 10 x fc (one decade each side). For fc = 995 Hz that is 100 Hz to 10 kHz. A wider range, 10 Hz to 100 kHz, shows two decades each side. Very low frequencies need a slower scope time scale, and very high frequencies can look jagged at a 5 us time step.

## Applications
- Noise filtering for sensor signals (for example before an ESP32 ADC pin)
- Anti-aliasing before sampling
- Switch debouncing
- Smoothing a PWM signal into a DC level
- Audio tone control

## Simulation (CircuitJS)

**Fixed-frequency test:** a 100 Hz, 5 V sine gave an output peak of **4.975 V**, so the gain is 4.975 / 5 = **0.995**, matching the calculation.

**Sweep test:** the source was set to a frequency sweep. First attempt had Min = Max = 100 Hz, which does not sweep (the source just stays at 100 Hz). Correct settings:

| Field | Value |
|---|---|
| Min Frequency | 100 Hz (fc / 10) |
| Max Frequency | 10000 Hz (10 x fc) |
| Sweep Time | 10 s (0.1 s was too fast to read) |
| Logarithmic | ticked |
| Max Voltage | 1 V (output peak reads directly as the gain) |
| Bidirectional | either |

CircuitJS also printed **f.3db = 994.718 Hz**, its own measurement of the cutoff, which matches the calculated 995 Hz.

![Fixed frequency](simulation/fixed-100hz.png)
![Sweep](simulation/sweep.png)

| Quantity | Calculated | Simulated |
|---|---|---|
| Cutoff frequency | 995 Hz | 994.7 Hz |
| Gain at 100 Hz | 0.995 | 0.995 (4.975 V / 5 V) |
| Gain at 1 kHz | 0.707 | |
| Gain at 10 kHz | about 0.1 | |

Simulation link: (paste CircuitJS link)

## Key takeaways
- fc is set by R and C. The input frequency is whatever the source provides.
- At fc the output is 70.7% of the input, with a 45 degree phase lag.
- Above fc the output falls by a factor of 10 for each 10 x increase in frequency.
- The same RC product that sets fc also sets the step-response time (tau).
- Check that the sweep Min and Max differ, or no sweep happens.

## Exercise
R = 10 kOhm, C = 10 nF.
1. What is the cutoff frequency?
2. What is the gain (ratio and dB) at 10 x fc?
3. How long does the output take to reach 63% of a step input?
4. What happens to a 5 V peak, 100 kHz sine wave passing through it? Give the approximate output amplitude.

**My answers:**

(fill in)
