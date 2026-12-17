# Day 06: 555 Timer in Astable Mode (Square-Wave Generator)

**Category:** Timing / digital

## What it does
Produces a continuous square wave with no input signal. The timing comes from two resistors and a capacitor. Used for LED flashers, tone generators, clock pulses and simple PWM.

## Circuit

| Part | Value |
|---|---|
| Supply | +5 V |
| R1 | 1 kOhm |
| R2 | 68 kOhm |
| C (timing) | 10 uF (first run), 0.1 uF (for scope viewing) |
| C (control pin 5) | 10 nF |
| LED series resistor | 330 Ohm |

![Circuit](circuit/circuit.png)

### Pins used

| Pin | Role |
|---|---|
| 8 (VCC), 1 (GND) | power |
| 4 (RESET) | tied to Vcc so the chip never resets |
| 7 (DIS) | discharge, junction of R1 and R2 |
| 6 (THR) and 2 (TRG) | tied together, monitor the capacitor voltage |
| 3 (OUT) | square-wave output |
| 5 (CTL) | control voltage, bypassed with 10 nF for noise immunity |

## How it works
Three equal resistors inside set two thresholds at **1/3 Vcc** and **2/3 Vcc**. Two comparators drive a flip-flop.

1. The capacitor charges through **R1 + R2**, output **HIGH**.
2. At **2/3 Vcc** the threshold comparator resets the flip-flop. Output goes **LOW** and the discharge transistor on pin 7 turns on.
3. The capacitor discharges through **R2 only**.
4. At **1/3 Vcc** the trigger comparator sets the flip-flop. Output goes **HIGH**, discharge stops, and charging begins again.

The capacitor voltage swings between 1/3 and 2/3 of Vcc (1.67 V to 3.33 V at 5 V) and the cycle repeats.

## Key formulas
```
t_high = 0.693 * (R1 + R2) * C
t_low  = 0.693 * R2 * C
T      = 0.693 * (R1 + 2*R2) * C
f      = 1.44 / ((R1 + 2*R2) * C)
Duty   = (R1 + R2) / (R1 + 2*R2)
```
The first HIGH period after power-up is longer, because the capacitor starts at 0 V: t = 1.1 * (R1 + R2) * C.

## Worked example

**Case A: C = 10 uF (LED blinker)**
- t_high = 0.693 x 69k x 10 uF = **0.478 s**
- t_low = 0.693 x 68k x 10 uF = **0.471 s**
- T = **0.95 s**, f = **1.05 Hz**
- Duty = 69 / 137 = **50%**
- First HIGH period after power-up: about **0.76 s**

**Case B: C = 0.1 uF (for the scope)**
- t_high = 0.693 x 69k x 0.1 uF = **4.78 ms**
- t_low = 0.693 x 68k x 0.1 uF = **4.71 ms**
- T = **9.5 ms**, f = **105 Hz**
- Duty = **50%**

**LED current (HIGH phase):** measured OUT = 4.99 V and LED = 1.78 V, so I = (4.99 - 1.78) / 330 = **9.7 mA**.

## Simulation modification: timing capacitor changed from 10 uF to 0.1 uF

**Problem:** with C = 10 uF the period is about 1 second, but the scope window shows only a few milliseconds. The scope and the voltage readout looked like pure DC: OUT read 4.99 V, the LED read 1.78 V, and at other moments the LED read 0 V. The 555 was working, but the slow blink looked flat.

**Fix:** change the timing capacitor from **10 uF to 0.1 uF** (right-click the capacitor, Edit). The frequency rises from about 1 Hz to about 105 Hz, so several cycles fit in the scope window.

**Result after the change:**

| Trace | Observed |
|---|---|
| OUT | square wave, about 5 V and 0 V |
| Capacitor (th) | triangle-like wave between about 1.7 V and 3.3 V |
| LED | pulses of about 2 V, in step with OUT |

The 10 uF value is for a visible LED blink on a real breadboard. The 0.1 uF value is for the simulator scope.

## Simulation note: which trace is which

Scoping a **component** (for example the capacitor) in CircuitJS shows **two traces**:

| Trace | What it is |
|---|---|
| Green | **voltage** across the component |
| Yellow | **current** through the component |

When I scoped the 100 nF capacitor, I saw a rising and falling green wave and a yellow sawtooth. I first read these as "not a square wave", but:
- the green trace is the capacitor voltage, with a maximum of **3.334 V**, which is exactly 2/3 of 5 V (the upper threshold)
- the yellow sawtooth is the capacitor **current** (positive while charging, negative while discharging)

Neither one is the 555 output. To see the square wave, right-click the **wire from the OUT pin** (between pin 3 and the 330 Ohm resistor) and choose **View in Scope**. Show it next to the capacitor voltage: OUT flips HIGH when the capacitor falls to 1/3 Vcc and LOW when it reaches 2/3 Vcc.

## Other troubleshooting notes
- A scope on the LED shows only the LED voltage (about 2 V when on), not the 555 output.
- Click **Reset** then **RUN** after changing a value, so the capacitor starts from 0 V.
- If everything is highlighted cyan, the whole circuit is selected. Click an empty area to deselect.
- Press Esc to leave Add Wire mode.
- Wiring check: pins 2 and 6 joined, pin 4 to +5 V, pin 1 to ground, capacitor bottom to ground.

## Key takeaways
- Duty cycle is always above 50%, because t_high includes R1 and t_low does not. Add a diode across R2 for 50% or less.
- R1 should be at least about 1 kOhm to limit the discharge current into pin 7.
- The 555 can source or sink about 200 mA, enough for a small load.
- A slow signal looks like DC on a short scope window. Match the timing to what you can observe.
- Always check what a scope is actually measuring (voltage or current, which node).

## Applications
LED flashers, buzzers and alarm tones, clock source for counters, PWM for dimming or motor speed, simple timers.

## Exercise
R1 = 2.2 kOhm, R2 = 22 kOhm, C = 0.1 uF, Vcc = 5 V.
1. What is the frequency?
2. What are t_high and t_low?
3. What is the duty cycle?
4. Between what two voltages does the capacitor swing?

**My answers:**
1. Frequency is how fast the output flips HIGH and LOW (cycles per second). It depends on R1, R2 and C. f = 1.44 / ((2.2k + 2 x 22k) x 0.1 uF) = **about 312 Hz** (period about 3.2 ms)
2. t_high is the time the output is HIGH, t_low the time it is LOW. t_high = 0.693 x 24.2k x 0.1 uF = **1.68 ms**, t_low = 0.693 x 22k x 0.1 uF = **1.53 ms**
3. Duty cycle is the fraction of each period the output is HIGH (the capacitor charging time compared with the whole cycle): 1.68 / 3.2 = **about 52%**
4. The capacitor swings between 1/3 Vcc and 2/3 Vcc: **1.67 V to 3.33 V**

## Simulation results

![OUT and capacitor voltage](simulation/out-and-capacitor.png)

| Quantity | Calculated | Simulated |
|---|---|---|
| Frequency (C = 10 uF) | 1.05 Hz | |
| Frequency (C = 0.1 uF) | 105 Hz | |
| Duty cycle | 50% | |
| Capacitor upper threshold | 3.33 V | 3.334 V |
| Capacitor lower threshold | 1.67 V | |
| LED current | about 9 mA | 9.7 mA |

Simulation link: (paste CircuitJS link)
