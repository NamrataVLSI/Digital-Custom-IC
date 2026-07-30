# Digital Custom IC Design

This repository showcases transistor-level digital custom IC design projects implemented using **Synopsys Custom Compiler** with the **SAED32/28 CMOS Process Design Kit (PDK)**.

The projects demonstrate a complete full-custom digital IC design flow, from transistor-level schematic design and functional simulation to custom layout, physical verification, parasitic extraction, and post-layout performance analysis.

---

# Projects

| Project | Scope |
|---------|-------|
| **01 – Transmission-Gate Logic** | Design and implementation of CMOS transmission-gate circuits including Inverter, AND, OR, NAND, NOR, XOR, XNOR, Multiplexer, and Demultiplexer. |
| **02 – Combinational Circuits** | Transistor-level implementation of arithmetic and combinational circuits including Half Adder, Full Adder, Half Subtractor, Full Subtractor, Decoder, Encoder, Multiplexer, and Demultiplexer. |
| **03 – Sequential Circuits** | Design of D Flip-Flops, T Flip-Flops, Master–Slave architectures, and edge-triggered sequential circuits with complete custom layout and physical verification. |
| **04 – Counters** | Design and verification of a transistor-level 4-bit asynchronous counter using custom sequential building blocks. |
| **05 – 11T Standard Cell Library** | Design and layout of an 11T standard cell library emphasizing fixed cell-height methodology, Euler path optimization, diffusion sharing, power rails, pin accessibility, routing strategy, and cell abutment. |
| **06 – Verification & Post-Layout Analysis** | Physical verification using DRC and LVS, parasitic extraction (PEX), extracted-view simulation, and post-layout performance evaluation. |

---

# Repository Structure

```text
Digital-Custom-IC/
├── README.md
├── 01-Transmission-Gate-Logic/
├── 02-Combinational-Circuits/
├── 03-Sequential-Circuits/
├── 04-Counters/
├── 05-11T-Standard-Cell-Library/
└── 06-Verification-and-Extraction/
```

---

# Standard Design Flow

| Step | Design Stage |
|:---:|--------------|
| **1** | Logic Definition & Boolean Analysis |
| **2** | Transistor-Level Schematic Design |
| **3** | Symbol Creation & Testbench Development |
| **4** | Functional Pre-Layout Simulation |
| **5** | Full-Custom Layout Implementation |
| **6** | Design Rule Check (DRC) |
| **7** | Layout Versus Schematic (LVS) |
| **8** | Parasitic Extraction (PEX) |
| **9** | Post-Layout Simulation |
| **10** | Timing, Power, Area, and Performance Analysis |

---

# Design Environment

| Category | Tool |
|----------|------|
| **Technology** | SAED32/28 CMOS PDK |
| **Schematic & Layout** | Synopsys Custom Compiler |
| **Circuit Simulation** | Synopsys PrimeSim |
| **Physical Verification** | Synopsys IC Validator |
| **Parasitic Extraction** | Synopsys StarRC |

---

# Technical Skills Demonstrated

| Circuit Design | Physical Design | Verification & Analysis |
|----------------|-----------------|-------------------------|
| Transmission-Gate Logic | Full-Custom Layout | Design Rule Check (DRC) |
| Combinational Circuit Design | 11T Standard Cell Methodology | Layout Versus Schematic (LVS) |
| Sequential Circuit Design | Euler Path Optimization | Parasitic Extraction (PEX) |
| Counter Design | Diffusion Sharing & Cell Abutment | Post-Layout Simulation |
| Hierarchical Digital Design | Power Rail Planning & Routing | Timing, Power, and Area Analysis |

---

# Project Deliverables

Each project includes:

- Design objectives and circuit specifications
- Logic function and truth table
- Euler path analysis (where applicable)
- Transistor-level schematic
- Symbol and testbench
- Pre-layout simulation results
- Full-custom layout
- DRC verification
- LVS verification
- Parasitic extraction (PEX)
- Post-layout simulation
- Performance analysis
- Design observations and key learnings



