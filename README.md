# Zero-Shot Time Series Foundation Models on Pakistan's National Grid (NTDC 2015–2020)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ali-Hassan-18/pakistan-ntdc-tsfm-pilot/blob/main/Pakistan_NTDC_ZeroShot_TSFM_Pilot.ipynb)

**DS-473 Time Series Analysis — Group 6 Diagnostic Pilot (Air University, FCAI, Islamabad)**  
*Submitted to:* **Dr. Qurat-ul-Ain**  
*Members:*
1. **Muhammad Ali Hassan** (`242852`) — Group Leader
2. **Malaika Salam** (`241963`)
3. **Ayesha Saleh** (`242893`)

---

## Overview
A strictly leak-free 24-hour day-ahead electricity load forecasting pilot on **Pakistan's NTDC National Grid hourly demand (Jan 1, 2015 – Apr 30, 2020; CC0 1.0 Zenodo archive)** empirically testing three verified literature gaps from **Meyer et al. (2025, *IEEE Access*)**, **Dube et al. (2026, *Energy Reports*)**, and **Thu Tun et al. (2026, *ECM: X*)**:

1. **Multi-Seasonal Context Scaling & Fair Benchmarking:** Sweeping zero-shot TSFM lookback history from `168h → 336h → 720h → 1440h` and benchmarking fairly against **Seasonal Naive (168h)**, **Biseasonal MSTL-ETS (24h+168h)**, and **Causal Direct Quantile LightGBM** over **365 complete non-overlapping 24-hour test blocks**.
2. **Frequency-Domain (Spectral) Failure Diagnosis:** Welch Power Spectral Density (PSD) breakdown across Low (`>168h`), Mid (`12–168h`), and High (`<12h`) frequency bands, comparing **median forecast PSD** vs. **individual sampled trajectory PSD** (Chronos-T5-Small, 50 samples) to separate cross-trajectory median phase cancellation from generative spectral collapse.
3. **Probabilistic Peak Risk Evaluation:** Full predictive quantile scoring (`CRPS`, `q90`/`q95` Pinball Loss, `PICP 80%/90%`, `PINAW`, and non-overlapping 24-hour block Diebold-Mariano tests with 7-day Newey-West HAC sensitivity checks).

---

## Repository Structure
Everything lives cleanly in **one single self-contained, fully executed notebook** (no scattered `.py` scripts):

```text
pakistan-ntdc-tsfm-pilot/
├── Pakistan_NTDC_ZeroShot_TSFM_Pilot.ipynb               # Single self-contained, executed notebook (Colab T4 GPU & local ready)
├── report/
│   ├── Group6_DS473_Pakistan_NTDC_TSFM_Pilot_IEEE.pdf    # Compiled 2-column IEEE conference paper report
│   └── Group6_DS473_Pakistan_NTDC_TSFM_Pilot_IEEE.tex    # LaTeX source (IEEEtran conference class)
├── results/
│   ├── summary_results.csv                               # Full 365-day evaluation table
│   ├── summer_peak_results.csv                           # Peak Summer (Jun–Aug 2019) breakdown
│   ├── dm_pvalues_mae.csv                                # Non-overlapping 24h block DM p-values (MAE)
│   ├── dm_pvalues_crps_core5.csv                         # Non-overlapping 24h block DM p-values (CRPS Core-5)
│   ├── dm_pvalues_pinball_q95.csv                        # Non-overlapping 24h block DM p-values (q95 Pinball)
│   └── audit_report.json                                 # Forensic data audit log
├── figures/
│   ├── fig0_eda_diagnostics.png                          # Classical TSA & baseline spectral EDA
│   ├── fig1_summer_peak_week.png                         # Peak summer week actual vs. forecasts & 90% PIs
│   ├── fig2_welch_psd_spectral.png                       # Log-log Welch PSD & dB spectral gain
│   ├── fig3_context_scaling.png                          # Multi-seasonal context scaling (L = 168h -> 1440h)
│   └── fig4_dm_heatmaps.png                              # Pairwise Diebold-Mariano heatmaps
├── predictions/                                          # Saved raw .npz predictions & 50-sample trajectories (Phase 2 ready)
└── data/NTDC_2015_2020.csv                               # CC0 1.0 Zenodo archive (auto-downloaded if absent)
```

---

## How to Run on Google Colab (T4 GPU) or Your Local Laptop

### Option A — Run Directly in Google Colab (Recommended, Free T4 GPU)
1. Click the **Open in Colab** badge at the top of this README.
2. In Colab, go to **Runtime → Change runtime type → T4 GPU**.
3. Run **Runtime → Run all**:
   - In a fresh Colab session (without `predictions/`), it automatically downloads `NTDC_2015_2020.csv` from Zenodo and runs all 5 model tiers end-to-end on the T4 GPU (~10 minutes).
   - Set `FORCE_RERUN = True` in Cell 1 to force a clean re-execution even when cached `.npz` files are present.

### Option B — Clone to Your Local Laptop
```bash
git clone https://github.com/Ali-Hassan-18/pakistan-ntdc-tsfm-pilot.git "/media/emperor/New Volume/University/Fifth Semester/Time Series Analysis/Lab/Project"
cd "/media/emperor/New Volume/University/Fifth Semester/Time Series Analysis/Lab/Project"
jupyter notebook Pakistan_NTDC_ZeroShot_TSFM_Pilot.ipynb
```
With `FORCE_RERUN = False` (default), all forensic audits, anti-leakage unit tests, EDA, metrics, Diebold-Mariano tests, and Figures 0–4 execute live in **~20 seconds** using the verified saved `.npz` predictions.
