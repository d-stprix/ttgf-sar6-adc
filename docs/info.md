## How it works

6-bit SAR ADC. The voltage on `ua[0]` (0 to 3.3 V) is converted to DOUT[5:0], with 1 LSB = 3.3 V / 64.

Test modes: TEST_EN = 1 drives the DAC from TEST_CODE. FORCE_EN = 1 replaces the comparator decision with FORCE_BIT. CMP_OBS shows the comparator output.

## How to test

Run `clk` at 100 kHz and pulse `rst_n` low. Apply VIN, then hold START high for one clock edge. Read DOUT[5:0] when DONE goes high, about 140 µs later.

## External hardware

An adjustable 0–3.3 V source on `ua[0]`.
