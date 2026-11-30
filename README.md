# 1-Bit Full Adder: Design & Comparative Analysis in Cadence Virtuoso

## Description
Designed and simulated five transistor-level 1-bit full adder architectures (Static CMOS, Hybrid CMOS, PTL, GDI, and Hybrid GDI) using Cadence Virtuoso and Spectre, comparing propagation delay, power consumption, and transistor count to evaluate low-power, high-speed VLSI designs.

Transistor-level design, simulation, and comparative analysis of **five 1-bit full adder topologies** (Static CMOS, Hybrid CMOS, Pass Transistor Logic, GDI, and Hybrid GDI) using Cadence Virtuoso and Spectre.

The circuits are evaluated based on **propagation delay, average power consumption, and transistor count**.

> **Key Result:** The Hybrid GDI adder (Circuit 5) achieves the lowest measured Cin-to-Sum delay (~65.19 ps), the lowest transistor count (~14), and a promising overall trade-off between speed, area, and power.

---

## Table of Contents

1. [Background](#background)
2. [Project Flow](#project-flow)
3. [Simulation Setup](#simulation-setup)
4. [Results](#results)
5. [Key Takeaways](#key-takeaways)
6. [Repository Structure](#repository-structure)
7. [How to Reproduce](#how-to-reproduce)
8. [Known Limitations](#known-limitations)
9. [Future Work](#future-work)
10. [Team](#team)
11. [References](#references)

---

## 1. Background

A **1-bit full adder** is a fundamental combinational logic circuit that performs binary addition on three input bits: A, B, and Cin (carry-in).

It produces two outputs:

- **Sum:** The result of binary addition.
- **Cout:** The carry-out generated from the addition.

### Boolean Expressions

```text
Sum  = A XOR B XOR Cin

Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)
```

### Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

Full adders are essential building blocks in ALUs, DSP datapaths, arithmetic logic circuits, and multi-bit adder architectures. Their delay, power consumption, and area directly influence the performance of larger digital systems.

### Project Objective

The objective of this project is to design and simulate five different transistor-level full adder architectures and compare their performance to identify an efficient topology for low-power and high-speed VLSI applications.

---

## 2. Project Flow

The project follows a transistor-level design and simulation workflow using Cadence Virtuoso and Spectre.

```mermaid
flowchart TD
    A["Define performance metrics"] --> B["Select five full adder topologies"]
    B --> C["Design transistor-level schematics in Virtuoso"]
    C --> D["Build testbench with PWL input sources"]
    D --> E["Run transient analysis using Spectre"]
    E --> F{"Do outputs match the truth table?"}
    F -- No --> C
    F -- Yes --> G["Measure propagation delay"]
    F -- Yes --> H["Measure average power"]
    C --> I["Count transistors"]
    G --> J["Compare performance"]
    H --> J
    I --> J
    J --> K["Identify the best-performing topology"]
```

### Topology Evolution

```mermaid
flowchart LR
    S["Static CMOS<br/>~24 T"] -->|"Transmission gates"| H["Hybrid CMOS<br/>~20 T"]
    S -->|"Pass switches"| P["Pass Transistor Logic<br/>~18 T"]
    S -->|"GDI cells"| G["GDI<br/>~16 T"]
    G -->|"CMOS inverters<br/>for swing restoration"| HG["Hybrid GDI<br/>~14 T"]
```

---

## 3. Simulation Setup

All five circuits were designed and simulated using Cadence Virtuoso and Spectre.

### Simulation Parameters

| Parameter | Configuration |
|---|---|
| Design Tool | Cadence Virtuoso |
| Schematic Editor | Virtuoso Schematic Editor |
| Simulation Tool | Spectre |
| Environment | ADE (Analog Design Environment) |
| Analysis Type | Transient Analysis |
| Simulation Duration | 0 to 10 µs |
| Supply Voltage | 1.8 V |
| Input Signals | Piecewise Linear (PWL) sources |
| Inputs | A, B, Cin |
| Delay Measurement | 50% input crossing to 50% output crossing |
| Power Measurement | Average instantaneous power drawn from VDD |

### Performance Metrics

**1. Propagation Delay**

Propagation delay represents the time taken by an input transition to produce the corresponding output transition.

The following paths were evaluated:

- Cin → Sum
- Cin → Cout

Delay was measured using 50% voltage crossings of the input and output signals.

**2. Average Power Consumption**

Average power was calculated from the instantaneous power drawn from the supply voltage during transient simulation.

**3. Transistor Count**

The number of MOS transistors used in each topology was counted from the corresponding transistor-level schematic.

---

## 4. Results

### 4.1 Propagation Delay and Transistor Count

The following table compares the measured propagation delays and estimated transistor counts of all five circuits.

| Circuit | Topology | Transistor Count | Cin → Sum | Cin → Cout |
|---|---|---:|---:|---:|
| 1 | Static CMOS | ~24 | 1.135 ns | 147.5 ns* |
| 2 | Hybrid CMOS | ~20 | 66.16 ps | 115.6 ps |
| 3 | PTL | ~18 | 2.873 ns | 2.918 ns |
| 4 | GDI | ~16 | 86.85 ps | 110.7 ps |
| 5 | Hybrid GDI | ~14 | **65.19 ps** | **104.4 ps** |

\* The Circuit 1 Cin-to-Cout measurement is likely affected by incorrect edge pairing. Refer to [Known Limitations](#9-known-limitations).

### 4.2 Average Power Consumption

| Circuit | Topology | Average Power |
|---|---|---:|
| 1 | Static CMOS | 505.8 nW |
| 2 | Hybrid CMOS | 331.5 nW |
| 3 | PTL | 240.6 nW |
| 4 | GDI | 158.4 nW |
| 5 | Hybrid GDI | To be updated |

**Note:** The Hybrid GDI power measurement is pending extraction from the ADE calculator.

### 4.3 Cin-to-Sum Delay Comparison

The following chart compares the measured Cin-to-Sum propagation delays.

```mermaid
xychart-beta
    title "Cin-to-Sum Propagation Delay"
    x-axis ["CMOS", "Hybrid CMOS", "PTL", "GDI", "Hybrid GDI"]
    y-axis "Delay (ps)" 0 --> 3000
    bar [1135, 66.16, 2873, 86.85, 65.19]
```

Lower propagation delay indicates faster circuit operation.

### 4.4 Performance Observations

- **Static CMOS:** Offers robust full-swing operation but has a relatively high transistor count.
- **Hybrid CMOS:** Achieves significantly lower measured delay compared with Static CMOS.
- **PTL:** Provides a compact transistor-level implementation, but its measured delay is relatively high.
- **GDI:** Reduces transistor count and average power consumption.
- **Hybrid GDI:** Achieves the lowest measured Cin-to-Sum and Cin-to-Cout delays, along with the lowest transistor count.

Based on the available measurements, Hybrid GDI demonstrates a promising balance between speed and transistor count.

---

## 5. Key Takeaways

- Implemented five transistor-level 1-bit full adder architectures using Cadence Virtuoso.
- Verified the functional behavior of the circuits against the full adder truth table.
- Performed transient simulations using Spectre.
- Compared propagation delays for Cin-to-Sum and Cin-to-Cout paths.
- Evaluated average power consumption across different topologies.
- Observed the impact of GDI-based logic on transistor count and power consumption.
- Identified Hybrid GDI as the most promising topology based on the available delay and transistor-count measurements.

---

## 6. Repository Structure

```text
1-Bit-Full-Adder/
│
├── README.md
│
├── docs/
│   └── Project_Report.pdf
│
├── schematics/
│   ├── ckt1_static_cmos.png
│   ├── ckt2_hybrid_cmos.png
│   ├── ckt3_ptl.png
│   ├── ckt4_gdi.png
│   └── ckt5_hybrid_gdi.png
│
├── simulation/
│   ├── waveforms/
│   │   ├── circuit1/
│   │   ├── circuit2/
│   │   ├── circuit3/
│   │   ├── circuit4/
│   │   └── circuit5/
│   │
│   └── testbench_inputs.md
│
├── results/
│   └── results.csv
│
└── LICENSE
```

---

## 7. How to Reproduce

Follow these steps to recreate the design and simulation workflow.

1. **Create a Library:** Open Cadence Virtuoso and create a new design library.

2. **Design the Circuits:** Draw the five transistor-level full adder schematics (`ckt1` to `ckt5`) using the appropriate NMOS and PMOS devices.

3. **Build the Testbench:**
   - Configure a 1.8 V DC supply.
   - Connect PWL voltage sources to A, B, and Cin.
   - Connect the outputs to the appropriate measurement nodes.

4. **Configure ADE:**
   - Select Spectre as the simulator.
   - Choose transient analysis.
   - Set the simulation duration to 10 µs.

5. **Run Simulation:** Execute the transient analysis and inspect the input and output waveforms.

6. **Verify Functionality:** Confirm that Sum and Cout match the expected full adder truth table for all eight input combinations.

7. **Measure Propagation Delay:** Use the ADE calculator to measure the propagation delay between corresponding 50% voltage crossings.

8. **Measure Average Power:** Calculate the average power drawn from VDD during transient simulation.

9. **Compare Results:** Record the delay, power consumption, and transistor count for all five implementations.

---

## 8. Known Limitations

The following limitations were identified during the design and simulation process.

- **Delay Measurement Artifacts:** Negative and microsecond-scale delay values observed in some measurements may result from incorrect pairing of input and output edge numbers. These are measurement artifacts rather than valid physical propagation delays. The affected paths must be re-measured using corresponding causal transitions.

- **Circuit 1 Cin-to-Cout Delay:** The measured value of 147.5 ns is likely affected by the same edge-selection issue, particularly since the other delay measurements are approximately 1.7–1.9 ns.

- **Approximate Transistor Counts:** Transistor counts for Circuits 2–5 are approximate and were estimated from the schematics.

- **Power Measurement Dependency:** Average power consumption depends on the applied input switching sequence and activity factor. The reported values correspond to the specific testbench stimulus used.

- **Pre-Layout Results:** All simulations were performed before physical layout and parasitic extraction. Actual post-layout performance may differ.

- **Incomplete Hybrid GDI Power Measurement:** The average power value for Circuit 5 is yet to be extracted from ADE.

---

## 9. Future Work

The project can be extended through the following improvements:

- Complete physical layout of all five full adder architectures.
- Perform Design Rule Check (DRC) and Layout Versus Schematic (LVS) verification.
- Run post-layout simulations with parasitic extraction.
- Evaluate Power-Delay Product (PDP) and Energy-Delay Product (EDP).
- Perform process corner simulations (TT, FF, and SS).
- Analyze performance across different supply voltages (1.2 V–1.8 V).
- Evaluate output voltage swing and noise margins for GDI-based circuits.
- Design multi-bit ripple-carry and carry-lookahead adders using the best-performing topology.

---

## 10. Team

| Name | Registration Number |
|---|---|
| Manasa V G | 24BEC1419 |
| Shruthi Narayanan | 24BEC1458 |
| Swetha S | 24BEC1042 |
| Janieshree P | 24BEC1088 |

**Project Guide:** Dr. Manikandan P

**Institution:** School of Electronics Engineering (SENSE), Vellore Institute of Technology, Chennai.

---

## 11. References

1. Morgenshtein, A., Fish, A., and Wagner, I. A. "Gate-Diffusion Input (GDI): A Power-Efficient Method for Digital Combinatorial Circuits." *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, 2002.

2. Shams, A. M., and Bayoumi, M. A. "A Novel High-Performance CMOS 1-bit Full-Adder Cell." *IEEE Transactions on Circuits and Systems II*, 2000.

3. Bui, H. T., Wang, Y., and Jiang, Y. "Design and Analysis of Low-Power 10-Transistor Full Adders Using Novel XOR-XNOR Gates." *IEEE Transactions on Circuits and Systems II*, 2002.

4. Weste, N. H. E., and Harris, D. *CMOS VLSI Design: A Circuits and Systems Perspective*, 4th Edition.

5. Rabaey, J. M., Chandrakasan, A., and Nikolic, B. *Digital Integrated Circuits: A Design Perspective*, 2nd Edition.

6. Cadence Design Systems. *Virtuoso Schematic Editor User Guide*.

---

**Built using Cadence Virtuoso and Spectre | VLSI Design & Simulation Project**
