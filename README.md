# CE3 Project 1 — Fading Channel Emulator and AI Channel Modelling

This repository contains the complete Communications Engineering 3 project.

## Files

- `CE3_P1_Fading_Channel_Project_PDF_Only.zip` — the full runnable project package, including Python source, figures, results, guides, and the PDF report.
- `CE3_P1_TeamXX_Report.pdf` — the report as a separate PDF.

## Run the project and generate the graphs

1. Download and extract the ZIP archive.
2. Install Python 3.10 or newer.
3. Open Command Prompt or Terminal inside the extracted project folder.
4. Install the required Python packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Run the simulation:

   ```bash
   python run_project.py
   ```

On Windows, you can use `py` instead of `python` in both commands.

The graphs will be saved in `figures/`; numeric results will be saved in `results/metrics.json` and the CSV files in `results/`.

## What the project covers

1. Clarke/Jakes Rayleigh fading and configurable Rician fading.
2. Envelope, autocorrelation, LCR/AFD, and tapped-delay-line validation.
3. BPSK/QPSK BER over AWGN, Rayleigh, Rician, and receive-diversity MRC channels.
4. A Random Forest extension for LOS/NLOS classification and Rician K-factor estimation.

The channel and AI dataset are simulated, not measured from a real network.
