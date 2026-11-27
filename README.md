# Two-Stage CMOS Op-Amp Design, Compensation & Noise Analysis

![Two-Stage CMOS Op-Amp Design](assets/banner.png)

**Electronics III · Sharif University of Technology · Final Project**

## Overview

This project covers the design, simulation, stability analysis, and optimization of a two-stage CMOS operational amplifier in **Keysight Advanced Design System (ADS)**. It also studies a common-source amplifier to explore the relationship between voltage gain, input-referred noise, device sizing, bias current, temperature, and bandwidth.

The work moves from transistor sizing and pole identification to compensation, system-level use of the amplifier, and noise-aware design trade-offs.

## Project scope

### Part 1 — Two-stage CMOS op-amp design

- Theoretical transistor sizing and bias-current selection.
- Open-loop AC response and phase-margin assessment.
- DC operating-point checks.
- Identification of internal poles by adding test capacitors to individual nodes.
- Analysis of the dominant pole and high-frequency poles/zeros.

The report uses a 1.8 V supply and a design target of more than 60 dB open-loop gain with power consumption below 1 mW. The theoretical gain estimate is 65.9 dB, and the selected branch-current budget is 400 µA.

![Two-stage CMOS op-amp schematic](assets/two_stage_opamp_schematic.png)

### Part 2 — Stability and frequency compensation

Three compensation approaches were investigated and tuned to a 60° phase-margin target.

| Compensation method | Compensation values | Unity-gain bandwidth |
|---|---|---:|
| Shunt (dominant-pole) | 22.014 pF | 38.25 MHz |
| Miller + nulling resistor | 940 fF + 2.51 kΩ | **433.6 MHz** |
| Common-gate | 1.94 pF | 296.1 MHz |

The report identifies **Miller compensation with a series nulling resistor** as the best overall option in this design: it meets the 60° phase-margin target with the smallest compensation capacitor and the highest reported unity-gain bandwidth.

![Miller compensation response](assets/miller_compensation_bode.png)

### Part 3 — System-level op-amp application

The compensated amplifier was converted into a reusable ADS symbol and evaluated in closed-loop configurations.

- Non-inverting closed-loop gain: 10.
- Feedback resistors: 90 kΩ and 10 kΩ.
- Capacitive-load cases: 20 pF and 10 pF.
- Uncompensated phase margins: 35° (20 pF) and 44.2° (10 pF).
- An external dual-feedback compensation approach was tuned to 60° phase margin:
  - 20 pF load: 175 fF feedback capacitor and 80 Ω isolation resistor.
  - 10 pF load: 60 fF feedback capacitor and 50 Ω isolation resistor.

The report also includes transient slew-rate evaluation using the generated op-amp symbol.

![Closed-loop compensation for 20 pF load](assets/closed_loop_compensation_20pf.png)

![Closed-loop compensation for 10 pF load](assets/closed_loop_compensation_10pf.png)

### Part 4 — Common-source amplifier noise analysis

A common-source amplifier with source degeneration was designed and analyzed. The baseline simulated gain was 16.861 dB, exceeding the 8 dB minimum target. Parameter sweeps examined:

- Source resistance \(R_S\)
- Drain resistance \(R_D\)
- Bias current \(I_D\)
- Transistor \(W/L\)
- Simulation temperature
- Low-pass and high-pass filtering effects on integrated RMS noise

The final reported design uses \(R_S = 500\,\Omega\), \(R_D = 10\,k\Omega\), and \(W/L = 55\). The simulated drain current is approximately 400 µA, and the report gives a final gain of about 20 dB with reduced noise across the examined frequency range.

![Optimized common-source noise and gain](assets/optimized_noise_gain.png)

## Key takeaways

- The initial op-amp design exhibited a negative phase margin, motivating compensation.
- Miller compensation with a nulling resistor provided the strongest reported bandwidth/stability trade-off.
- Capacitive loading reduced closed-loop phase margin and required external compensation.
- The common-source study demonstrated that gain and input-referred noise depend on the joint selection of source/drain resistance, bias current, transistor size, and bandwidth.

## Repository structure

```text
two-stage-cmos-opamp-design/
├── README.md
├── assets/
│   ├── banner.png
│   ├── two_stage_opamp_schematic.png
│   ├── open_loop_bode.png
│   ├── miller_compensation_bode.png
│   ├── closed_loop_compensation_20pf.png
│   ├── closed_loop_compensation_10pf.png
│   ├── common_source_schematic.png
│   └── optimized_noise_gain.png
├── ads_workspaces/
│   ├── MyFirstWorkspace_wrk_part1/
│   ├── MyFirstWorkspace_wrk_part2/
│   ├── MyFirstWorkspace_wrk_part4/
│   └── MyWorkspace_wrk_part3/
└── docs/
    └── Electronics_III_Project_Report.pdf
```

## Opening the ADS workspaces

1. Install a compatible version of **Keysight ADS**.
2. Open the relevant `workspace.ads` file inside `ads_workspaces/`.
3. Configure the required **TSMC 0.18 RF process design kit (PDK)** in ADS before running simulations.
4. Use the report in `docs/` to identify the design stage, tuning values, and simulation plots.

### Packaging note

The supplied archive contained large ADS simulation datasets and a converted TSMC18RF design-kit library. The generated GitHub package retains the ADS workspace configuration and schematic source files, but excludes generated `.ds` simulation caches and the foundry PDK library. The PDK is not redistributed in this repository; use an authorized installation compatible with your ADS environment.

## Tools

- Keysight ADS
- CMOS transistor-level design
- AC and transient simulation
- Pole/zero and phase-margin analysis
- Noise analysis and parameter sweeps

---

*The bundled report copy has the student-number identifier redacted. The included ADS workspaces are source project snapshots; the excluded simulation datasets can be regenerated in a configured ADS environment.*
