# Testbench Directory

This directory contains Verilog testbenches used to verify the functionality of the RTL modules.

## Subdirectories

- `ARITHMETIC/` – Testbenches for Half Adder, Full Adder, Ripple Carry Adder and Parameterized N-bit Adder.
- `GATES/` – Testbench for basic logic gates.
- `MUX/` – Testbenches for 2:1 and 4:1 Multiplexers.

## Verification Methodology

- Apply input combinations to the DUT.
- Calculate and compare expected outputs.
- Check actual outputs against expected outputs.
- Report errors and final test status.
- Generate FSDB waveform data for analysis using Synopsys Verdi.

The original testbench source files will be uploaded after access to the Synopsys server is restored.
