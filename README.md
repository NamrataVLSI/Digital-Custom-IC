# Digital Custom IC Design

This repository showcases transistor-level digital custom IC designs developed using **Synopsys Custom Compiler** with the **SAED32/28 CMOS PDK**.

I designed, simulated, laid out, and physically verified transmission-gate logic cells, sequential circuits, and a 4-bit asynchronous counter using a complete custom IC flow from schematic entry through DRC, LVS, parasitic extraction, and post-layout validation.

## Project Highlights

- Transmission-gate-based logic cells
- Positive- and negative-edge-triggered D flip-flops
- Positive- and negative-edge-triggered T flip-flops
- Master–slave sequential architectures
- 4-bit asynchronous counter
- Full-custom transistor-level layouts
- DRC-clean and LVS-matched implementations
- Parasitic extraction and extracted-view analysis

## Featured Projects

### Transmission-Gate Logic

Implemented transistor-level transmission-gate circuits including:

- Inverter
- AND
- OR
- NAND
- NOR
- XOR
- XNOR
- Multiplexer
- Demultiplexer

Each circuit includes schematic design, functional simulation, custom layout, DRC, LVS, and extracted-layout verification.

### Sequential Circuits

Designed and implemented:

- D flip-flop
- Positive-edge-triggered master–slave D flip-flop
- Negative-edge-triggered master–slave D flip-flop
- Positive-edge-triggered master–slave T flip-flop
- Negative-edge-triggered master–slave T flip-flop

These designs demonstrate clock-controlled storage, complementary clocking, master–slave operation, transistor-level timing, and layout-aware implementation.

### 4-Bit Asynchronous Counter

Integrated custom-designed flip-flop stages into a 4-bit asynchronous counter and verified the complete circuit through pre-layout simulation, physical layout, DRC, LVS, and parasitic extraction.

## Design Flow

```text
Logic Definition
      ↓
Transistor-Level Schematic
      ↓
Symbol and Testbench
      ↓
Pre-Layout Simulation
      ↓
Custom Layout
      ↓
DRC
      ↓
LVS
      ↓
Parasitic Extraction
      ↓
Post-Layout Verification
```

## Tools and Technology

- **Schematic and Layout:** Synopsys Custom Compiler
- **Simulation:** Synopsys PrimeSim
- **Physical Verification:** Synopsys IC Validator
- **Parasitic Extraction:** Synopsys StarRC
- **Technology:** SAED32/28 CMOS PDK

## Repository Structure

```text
Digital-Custom-IC/
├── README.md
├── 01-Transmission-Gate-Logic/
├── 02-Combinational-Circuits/
├── 03-Sequential-Circuits/
├── 04-Counters/
├── 05-Standard-Cell-Layout/
└── 06-Verification-and-Extraction/
```

## Skills Demonstrated

- Transistor-level digital circuit design
- Transmission-gate logic
- Sequential logic and master–slave architecture
- Hierarchical circuit integration
- Full-custom layout
- Clock and signal routing
- Power-rail planning
- DRC and LVS debugging
- Parasitic extraction
- Post-layout functional verification

## Documentation

Each project includes:

- Circuit objective
- Operating principle
- Truth table or state behavior
- Transistor-level schematic
- Testbench
- Pre-layout waveform
- Layout implementation
- DRC result
- LVS result
- Extracted layout
- Post-layout result
- Design observations

