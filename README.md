# GPS Signal Monitoring Using SDR

## Project Overview

This project focuses on the software-based simulation, reception and monitoring of GPS L1 C/A signals using Software Defined Radio (SDR) tools.

GPS signals are simulated using GPS-SDR-SIM, processed using GNSS-SDR, and analysed in MATLAB.

## Tools Used

- GPS-SDR-SIM – GPS signal simulation
- GNSS-SDR v0.0.22 – Signal acquisition and tracking
- MATLAB – Signal processing and visualisation
- Ubuntu (WSL2) – Simulation and receiver environment

## Project Workflow

1. Generate simulated GPS L1 C/A signals using GPS-SDR-SIM.
2. Process the generated I/Q samples using GNSS-SDR.
3. Acquire and track available GPS satellites.
4. Export tracking results.
5. Analyse the tracking data and simulated I/Q samples using MATLAB.

## Signal Analysis

The following parameters and visualisations have been obtained:

- C/N₀ versus time for eight tracked GPS satellites.
- Doppler frequency versus time for eight tracked GPS satellites.
- Prompt correlator magnitude versus time for eight tracked GPS satellites.
- GPS signal frequency spectrum using FFT.
- GPS signal spectrogram.

## Repository Structure

- `code/` – GNSS-SDR configuration.
- `outputs/` – Generated plots and analysis results.

## Current Progress

Successfully simulated GPS L1 C/A signals, processed them using GNSS-SDR, and generated signal-monitoring visualisations using MATLAB.

## Future Scope

- Further analysis of GPS signal characteristics.
- Investigation of GPS frequency-band monitoring.
- Extension towards multi-band GPS and NavIC signal monitoring and switching.