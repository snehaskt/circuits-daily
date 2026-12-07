# Day 03: BJT as a Switch (ESP32 LED Driver)

**Category:** Analog, switching

## What it does
A small GPIO current controls a larger load current. The transistor runs fully OFF (cutoff) or fully ON (saturation), unlike the amplifier on Day 01, which stays in the active region.

## Circuit
- **GPIO:** ESP32 output, 0 V (LOW) or 3.3 V (HIGH)
- **RB:** limits the base current
- **Q1:** NPN transistor (the switch)
- **RC:** limits the LED current
- **LED:** the load, powered from +5 V

| Part | Value |
|---|---|
| Supply | +5 V |
| RB | 1 kOhm |
| RC | 150 Ohm |
| LED | red, about 2 V, 20 mA |
| Q1 | NPN (for example BC547 or 2N2222) |

![Circuit](circuit/circuit.png)

## How it works
**GPIO = 0 V (LED off):** VBE is far below 0.7 V, so no base current flows. The transistor is in cutoff and acts like an open switch. No current through the LED.

**GPIO = 3.3 V (LED on):**
1. Base current flows: `IB = (3.3 - 0.7) / 1k = 2.6 mA`
2. The transistor turns on and saturates. VCE drops to about 0.2 V.
3. Current path: +5 V -> RC -> LED -> collector -> emitter -> GND
4. The load limits IC to about 18.7 mA.

The 5 V supply does the work. The GPIO only sends the control signal.

## States

| | Cutoff (OFF) | Saturation (ON) |
|---|---|---|
| GPIO | 0 V | 3.3 V |
| IB | 0 | large |
| IC | about 0 | set by the load |
| VCE | about Vcc | about 0.2 V |
| Acts like | open switch | closed switch |

## Design rules
```
IC = (Vcc - VLED - VCE(sat)) / RC
IB >= IC / beta_forced          use beta_forced = about 10, not 100
RB = (VGPIO - 0.7 V) / IB
```

## Worked example
- RC = (5 - 2 - 0.2) / 20 mA = 140 Ohm -> use **150 Ohm**, IC = **18.7 mA**
- IB needed = 18.7 mA / 10 = **1.9 mA**
- RB = (3.3 - 0.7) / 1.9 mA = 1.4 kOhm -> use **1 kOhm**, IB = **2.6 mA**

Voltage check (ON state): RC 2.8 V + LED 2 V + VCE 0.2 V = 5 V.

## Important points
- Do not use beta = 100 to calculate the base current. The transistor could stay in the active region, get hot and give a weak output.
- **Inductive loads** (relay, motor) need a **flyback diode** across the load (cathode toward +V), or the switch-off spike can destroy the transistor.
- Check the transistor current rating: BC547 about 100 mA, 2N2222 about 800 mA. For heavier loads use a MOSFET.
- Taking the output at the collector inverts the logic. This is the basis of a NOT gate.

## Comparison with Day 01

| | Day 01 amplifier | Day 03 switch |
|---|---|---|
| Region | Active | Cutoff / saturation |
| Input | small AC signal | HIGH / LOW logic level |
| Output | scaled copy of signal | ON / OFF |
| Bias network | essential | one base resistor |

## Applications
Driving relays, buzzers, motors and LED strips from an ESP32 or Arduino, level shifting, basic logic gates.

## Exercise
A 12 V relay with a 240 Ohm coil is driven from a 3.3 V GPIO, using beta_forced = 10.
1. What is the coil current IC (VCE(sat) = 0.2 V)?
2. What minimum IB is needed?
3. What RB would you choose (standard value at or below the calculated one)?
4. Why is a diode needed across the coil, and which way does it face?

**My answers:**

(fill in)

## Simulation
CircuitJS settings: 1 kHz square wave source, 0 to 3.3 V (amplitude 1.65 V, offset 1.65 V). Set the LED forward voltage to about 2 V. Scope the input and the collector together.

![Input and collector](simulation/input-collector.png)

| Quantity | Calculated | Simulated |
|---|---|---|
| IC (ON) | 18.7 mA | |
| VCE (ON) | 0.2 V | |
| Collector (OFF) | about 5 V | |

Simulation link: (paste CircuitJS link)
