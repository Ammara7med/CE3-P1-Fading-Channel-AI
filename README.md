# CE3 Project 1 — Fading Channel Emulator and AI Channel Modelling

This repository contains the complete Communications Engineering 3 project package.

## Files

- `CE3_P1_Fading_Channel_Project.zip` — the complete project folder, including Python source code, figures, simulation results, the report, and demo notes.
- `CE3_P1_TeamXX_Report.docx` — editable report.
- `CE3_P1_TeamXX_Report.pdf` — report PDF.

## Run the project

Download and extract the ZIP archive. In the extracted project folder, install the packages listed in `requirements.txt`, then run:

```bash
python reproduce_all.py
```

The script regenerates the channel simulations, plots, metrics, and report. The simulation uses a fixed random seed (4022026) so the generated results are reproducible.

## What it covers

1. Clarke/Jakes Rayleigh fading and configurable Rician fading.
2. Envelope, autocorrelation, LCR/AFD, and tapped-delay-line validation.
3. BPSK/QPSK BER over AWGN, Rayleigh, Rician, and receive-diversity MRC channels.
4. A Random Forest extension for LOS/NLOS classification and Rician K-factor estimation.

## Limitations

- The channel and AI data are simulated, not measured from a real network.
- The tapped-delay profile is an illustrative example, not a field measurement.
- Results from the synthetic AI dataset do not establish performance on real mobile networks.
