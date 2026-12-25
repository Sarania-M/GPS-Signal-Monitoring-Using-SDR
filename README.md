# GPS Signal Monitoring Using SDR

## Overview
A GPS L1 C/A signal simulation and monitoring project using GPS-SDR-SIM and GNSS-SDR.

## Objectives
- Generate simulated GPS signals.
- Analyse signal amplitude and frequency characteristics.
- Perform FFT and spectrogram analysis.
- Study GPS satellite acquisition and tracking.
- Estimate and monitor C/N₀ over time.

## Tools
- GPS-SDR-SIM
- GNSS-SDR
- Python
- NumPy, SciPy and Matplotlib
- Ubuntu (WSL2)
- GNSS-SDR: Installed and configured

## Project Status
Initial setup completed. GPS navigation data downloaded. Signal simulation and analysis are in progress./n
Downloaded GPS broadcast navigation data: brdc3510.26n (17 December 2026)./n
GPS-SDR-SIM source code downloaded and successfully compiled using GCC on Ubuntu (WSL2)./n
Generated the first five-second stationary GPS L1 C/A simulation using GPS-SDR-SIM and broadcast ephemeris data.

## Software Setup

**GPS-SDR-SIM**
- Repository: https://github.com/osqzss/gps-sdr-sim
- Language: C
- Environment: Ubuntu (WSL2)
- Compiler: GCC

**Compilation:**
```bash
gcc gpssim.c -lm -O3 -o gps-sdr-sim
```

**Status:** Successfully compiled / In progress.

## Results
Plots and experimental results will be added as the project develops.
