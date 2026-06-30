# Push-Pull Power Amplifier — Crossover Distortion Correction

A comparative study of push-pull power amplifier topologies designed and
simulated in LTspice, demonstrating crossover distortion and three distinct
correction techniques to eliminate it.

## Overview
A basic complementary push-pull amplifier using NPN/PNP transistor pairs
(2N2222 / 2N2907) exhibits crossover distortion near the zero-crossing point
due to the ~0.7V base-emitter turn-on voltage of each transistor. This
project simulates the distortion, then implements and verifies three
correction techniques.

## Circuits Implemented
| Circuit | Technique | Result |
|---|---|---|
| Basic Push-Pull | None (baseline) | Visible crossover distortion |
| Diode-Biased Push-Pull | 1N4148 diode pair pre-biasing | Distortion eliminated |
| Resistor-Divider Biased | Variable resistor biasing (R13/R14) | Distortion eliminated |
| V_BE Multiplier Biased | Transistor-based V_BE multiplier (R9/R10) | Distortion eliminated |

Supporting circuits also explored:
- Single-ended NPN/PNP emitter followers (showing half-cycle-only operation)
- Op-amp driven push-pull stage (LM741 + complementary pair, solving
  op-amp current-drive limitations for low-impedance loads)
- Darlington pair and current mirror sub-circuits

## Tools
- **LTspice** — circuit simulation (transient analysis, `.tran 0 3.01 3`)

## Files
| File | Description |
|------|-------------|
| `PushPullAmplifier.asc` | Main schematic — all push-pull topologies and bias correction circuits |
| `Exp4ClassABAmplifier6VConst.asc` | Class AB single-stage amplifier with fixed bias |
| `DarlingtonPair.asc` | Darlington pair amplifier configuration |
| `CurrentMirrors.asc` | PMOS/PNP current mirror circuits |
| `lm741.lib` | LM741 op-amp SPICE model |

## How to Run
1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) (free)
2. Open `PushPullAmplifier.asc`
3. Run the simulation (F2 / Run)
4. Right-click the plot → Add Trace → select output nodes to compare

## Key Result
Overlaying the basic push-pull output against the three corrected outputs
on a single plot shows the basic design has a visible flat "dead zone" near
each zero-crossing, while all three correction techniques produce a clean,
undistorted sinusoidal output up to ~2V peak amplitude.

## Components Used
- Transistors: 2N2222 (NPN), 2N2907 (PNP)
- Diodes: 1N4148
- Op-amp: LM741
- Load: 8Ω (resistive, representing speaker load)
- Input: 300Hz sine wave, 2V amplitude