# rc-lowpass-filter-esim
RC low-pass filter designed and simulated in eSim(Ngspice) and analyzed with Python
# RC Low-Pass Filter: eSim + Python

Design and simulation of a first-order RC low-pass filter using eSim
(FOSSEE) with Ngspice, with the frequency response analyzed in Python.

## Circuit
- R1 = 1 kΩ, C1 = 100 nF
- Theoretical cutoff: fc = 1 / (2πRC) ≈ 1591 Hz

![Schematic](schematic.png)

## Simulation
AC analysis, 10 Hz to 100 kHz, 100 points per decade.

![eSim plot](simulation.png)

## Python Analysis
`analyze.py` loads the exported Ngspice data, finds the -3 dB point,
and plots the frequency response.

![Frequency response](rc_filter.png)

## Results
| Quantity | Value |
|---|---|
| Theoretical fc | 1591 Hz |
| Simulated fc | (your value) Hz |

## How to Run
1. Open `RC_LowPass.cir.out` in eSim and run the AC simulation
2. Export data: `wrdata rc_output.txt frequency vdb(out)`
3. Run: `python analyze.py`

## Requirements
- eSim (https://esim.fossee.in)
- Python 3, NumPy, Matplotlib

## What I Learned
- Schematic capture and Ngspice simulation in eSim
- Reading frequency response and the -3 dB cutoff
- Automating analysis with Python
