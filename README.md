# Digital Arithmetic Logic Circuit Library Using Verilog HDL

**Author:** ASHWIN S  
**Project:** VLSI Design and Semiconductor Engineering – Task 1  
**Domain:** Digital Design and RTL Verification

---

## 1. Project Overview

This project focuses on the design, implementation, and functional verification of fundamental digital arithmetic and logic circuits using Verilog Hardware Description Language (HDL).

The objective is to develop a reusable digital circuit library, write self-checking testbenches, perform RTL simulation, and analyze circuit behavior using Synopsys EDA tools.

## 2. Objectives

- Understand fundamental digital logic operations.
- Design combinational circuits using Verilog HDL.
- Implement arithmetic circuits using modular RTL design.
- Develop self-checking Verilog testbenches.
- Verify functionality through simulation.
- Analyze input and output waveforms.
- Document truth tables, Boolean expressions, and circuit diagrams.

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | RTL design |
| Synopsys VCS | RTL simulation |
| Synopsys Verdi | Waveform analysis |
| Linux | Development environment |
| Git and GitHub | Version control and project hosting |

## 4. Implemented Circuits

### A. Basic Logic Gates
- AND Gate
- OR Gate
- NOT Gate
- NAND Gate
- NOR Gate
- XOR Gate
- XNOR Gate

### B. Arithmetic Circuits
- Half Adder
- Full Adder
- 4-bit Ripple Carry Adder
- Parameterized N-bit Adder

### C. Multiplexers
- 2:1 Multiplexer
- 4:1 Multiplexer

## 5. Verification Summary

The implemented circuits were tested using Verilog testbenches and Synopsys VCS.

| Circuit | Verification | Result |
|---|---:|---|
| Basic Logic Gates | All input combinations | PASS |
| Half Adder | 4 vectors | PASS |
| Full Adder | 8 vectors | PASS |
| 2:1 Multiplexer | 8 vectors | PASS |
| 4:1 Multiplexer | 64 vectors | PASS |
| 4-bit Ripple Carry Adder | 512 vectors | PASS |
| Parameterized N-bit Adder | 4-, 8-, 16-bit configurations | PASS |

All reported functional tests completed with zero errors.

## 6. Project Directory Structure

```text
DIGITAL_PROJECTS/
│
├── RTL/
│   ├── ARITHMETIC/
│   ├── GATES/
│   ├── MUX/
│   └── TOP/
│
├── TESTBENCH/
│   ├── ARITHMETIC/
│   ├── GATES/
│   └── MUX/
│
├── SYNOPSYS/
│   ├── VCS/
│   ├── VERDI/
│   ├── SPYGLASS/
│   ├── DESIGN_COMPILER/
│   └── ICC2/
│
├── DOCS/
│   ├── BLOCK_DIAGRAMS/
│   ├── DIAGRAMS/
│   ├── K_MAPS/
│   └── SCREENSHOTS/
│
├── REPORTS/
│   ├── LINT/
│   ├── SIMULATION/
│   ├── SYNTHESIS/
│   └── PHYSICAL_DESIGN/
│
├── PROJECT_REPORT/
├── LINUX/
├── README.md
└── DAILY_PROGRESS.md
```

## 7. Simulation and Verification Methodology

1. Develop the RTL module using Verilog HDL.
2. Develop a corresponding testbench.
3. Compile the RTL and testbench using Synopsys VCS.
4. Execute the simulation.
5. Check the outputs against expected results.
6. Generate FSDB waveform files.
7. Analyze signal transitions using Synopsys Verdi.
8. Record simulation results and documentation.

## 8. Learning Outcomes

- Practical understanding of combinational digital circuits.
- Experience in modular Verilog RTL development.
- Understanding of arithmetic circuit architecture.
- Testbench development and functional verification.
- Familiarity with Synopsys VCS and Verdi.
- Linux-based EDA project workflow.

## 9. Project Status

**RTL Implementation:** Completed  
**Functional Simulation:** Completed for listed circuits  
**Waveform Analysis:** Performed  
**Documentation:** In progress  
**GitHub Repository:** Project upload in progress

---

**Author: ASHWIN S**

*Digital Design | Verilog HDL | VLSI Engineering*
