# Circuits Daily

One circuit learned per day. Each day covers how the circuit works, the key formulas, a worked example, an exercise, and a simulation in CircuitJS with calculated-versus-simulated results.

**Level:** intermediate (transistors, op-amps), mixed topics across analog, digital and power electronics.

## Progress

| Day | Circuit | Category | Key idea |
|-----|---------|----------|----------|
| 01  | [Common-emitter amplifier](day-01-common-emitter-amplifier/notes.md) | Analog / BJT | Bias first, then gain: Av = -RC / re |
| 02  | [Inverting op-amp amplifier](day-02-inverting-op-amp/notes.md) | Analog / Op-amp | Virtual ground, Av = -Rf / Rin |
| 03  | [BJT as a switch](day-03-bjt-switch/notes.md) | Analog / Switching | Saturation, design with beta_forced = 10 |
| 04  | [Bridge rectifier with filter](day-04-bridge-rectifier/notes.md) | Power electronics | AC to DC, ripple = I / (2 f C) |
| 05  | [Voltage regulator and complete DC supply](day-05-voltage-regulator/notes.md) | Power electronics | Reference plus pass transistor, 4.9 V measured |
| 06  | [555 timer astable](day-06-555-timer-astable/notes.md) | Timing / digital | f = 1.44 / ((R1 + 2 R2) C) |
| 07  | [RC low-pass filter](day-07-rc-low-pass-filter/notes.md) | Analog / Filters | fc = 1 / (2 pi R C) |

## Folder layout

Every day uses the same structure:

```
day-NN-circuit-name/
├── notes.md        theory, formulas, worked example, doubts, exercise
├── circuit/        schematic image and CircuitJS export (circuit.txt)
└── simulation/     waveform screenshots and results
```

## What each notes.md contains

- What the circuit does and where it is used
- Parts and values
- How it works, step by step
- Key formulas and a worked example
- Doubts and clarifications from the learning session
- An exercise with my answers
- Simulation settings and a calculated-versus-simulated table

## Running the simulations

1. Open [CircuitJS](https://falstad.com/circuit/circuitjs.html).
2. Choose **File, Import From Text** and paste the contents of a day's `circuit/circuit.txt`, or open the share link in that day's notes.
3. Press **Reset**, then **RUN**.

Tips learned along the way:
- If the button shows a red **STOP**, the simulation is paused.
- "Wire loop detected" means a wire or source forms a closed loop. Fix the wiring.
- All ground symbols in CircuitJS are the same node.
- Match the signal speed to the scope window. A 1 Hz signal looks like DC on a few-millisecond scope.

## Tools

- Simulator: CircuitJS (falstad.com/circuit)
- Notes: Markdown, committed daily
