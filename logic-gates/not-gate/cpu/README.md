# NOT gate (CPU version)                                                                                                                                           

An RTL (resistor-transistor logic) NOT gate built around one NPN transistor (BC547C) used as a low-side switch, with its emitter connected to ground.              
R1 is the pull-up resistor between +5 V and the collector, and R2 is the base resistor between the input and the base. The output is taken from the collector.     
                                                                                                                                                                    
## Schematic                                                                                                                                                       

![NOT gate schematic](not-gate.svg)                                                                                                                                

## Components

| Ref | Part | Role |
|---|---|---|
| $Q_{1}$ | BC547C | Low-side switch; inverts the input |
| $R_{1}$ | $4.7\ \text{k}\Omega$ | Pull-up; limits the collector current |
| $R_{2}$ | $68\ \text{k}\Omega$ | Limits the base current |

## How it works

**`Input_A = 0` ($\text{LOW},\ \text{GND}$).** No current flows through $R_2$ into the base, so $Q_1$ is in cut-off and behaves like an open switch. Nothing pulls the collector down, so $R_1$ pulls the output up to $+5\ \text{V}$ and `Output` is HIGH.

**`Input_A = 1` ($\text{HIGH},\ 5\ \text{V}$).** The input pushes a current through $R_2$ into the base, so $Q_1$ saturates and connects the collector to ground. The current through $Q_1$ is now limited by $R_1$, which drops almost the whole supply voltage, and `Output` falls to $V_{\mathrm{CE(sat)}} \approx 0.2\ \text{V}$, which is LOW.

## Truth table

| `Input_A` | `Output` | $Q_1$ state | $V_{\mathrm{out}}$ |
|:---:|:---:|:---:|:---:|
| $0$ | $1$ | cut-off | $\approx 5\ \text{V}$ |
| $1$ | $0$ | saturation | $\approx 0.2\ \text{V}$ |

## Electrical calculations

### Assumptions
