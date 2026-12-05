# Multiplexer – RTL

This directory contains Verilog HDL implementations of multiplexers.

## Implemented Modules

| File | Description |
|---|---|
| mux2to1.v | 2:1 Multiplexer |
| mux4to1.v | 4:1 Multiplexer |

## Design Methodology

### 2:1 Multiplexer
- Two data inputs: D0 and D1
- One select input: S
- One output: Y
- Boolean expression: Y = S'D0 + SD1

### 4:1 Multiplexer
- Four data inputs: D0, D1, D2 and D3
- Two select inputs: S1 and S0
- One output: Y
- Select inputs determine which data input reaches the output.

Original Verilog source files will be uploaded from the verified project directory.
