# Multiplexer – Testbench

This directory contains testbenches for verifying multiplexer RTL modules.

## Testbench Files

| File | Design Under Test |
|---|---|
| mux2to1_tb.v | 2:1 Multiplexer |
| mux4to1_tb.v | 4:1 Multiplexer |

## Verification Summary

| Design | Test Vectors | Errors |
|---|---:|---:|
| 2:1 MUX | 8 | 0 |
| 4:1 MUX | 64 | 0 |

## Verification Methodology

- Apply all possible input combinations.
- Change select-line combinations.
- Verify output against the selected data input.
- Compare actual and expected outputs.
- Generate FSDB waveforms for analysis.

Simulation Tool: Synopsys VCS
Waveform Viewer: Synopsys Verdi

Original testbench files will be uploaded from the verified project directory.
