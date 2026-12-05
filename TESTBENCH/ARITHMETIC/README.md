# Arithmetic Circuits – Testbench

This directory contains testbenches for verifying arithmetic RTL modules.

## Testbench Files

| File | Design Under Test |
|---|---|
| half_adder_tb.v | Half Adder |
| full_adder_tb.v | Full Adder |
| ripple_carry_adder_4bit_tb.v | 4-bit Ripple Carry Adder |
| parameterized_nbit_adder_tb.v | Parameterized N-bit Adder |

## Verification Summary

| Design | Test Vectors | Errors |
|---|---:|---:|
| Half Adder | 4 | 0 |
| Full Adder | 8 | 0 |
| 4-bit Ripple Carry Adder | 512 | 0 |
| Parameterized N-bit Adder | 1536 per width | 0 |

## Verification Methodology

- Apply input combinations to each design.
- Calculate expected arithmetic results.
- Compare actual outputs against expected outputs.
- Count and report mismatches.
- Generate FSDB waveforms for analysis.

Simulation Tool: Synopsys VCS  
Waveform Viewer: Synopsys Verdi

Original testbench files will be uploaded from the verified project directory.
