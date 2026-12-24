# Zero-Shot Time Series Foundation Models on Pakistan's National Grid (NTDC 2015–2020)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ali-Hassan-18/pakistan-ntdc-tsfm-pilot/blob/main/Pakistan_NTDC_ZeroShot_TSFM_Pilot.ipynb) · [View 8-Slide Presentation (Google Slides)](https://docs.google.com/presentation/d/17sJqK3Dphvsn9E8g9SstKtzUI30Gsjk-w18KWBontwY/edit)

**DS-473 Time Series Analysis — Group 6 Diagnostic Pilot (Air University, FCAI, Islamabad)**  
*Submitted to:* **Dr. Qurat-ul-Ain**  
*Members:*
1. **Muhammad Ali Hassan** (`242852`) — Group Leader
2. **Malaika Salam** (`241963`)
3. **Ayesha Saleh** (`242893`)

---

## Overview
A strictly leak-free 24-hour day-ahead electricity load forecasting pilot on **Pakistan's NTDC National Grid hourly demand (Jan 1, 2015 – Apr 30, 2020; CC0 1.0 Zenodo archive)** empirically testing three verified literature gaps from **Meyer et al. (2025, *IEEE Access*)**, **Dube et al. (2026, *Energy Reports*)**, and **Thu Tun et al. (2026, *ECM: X*)**, with an additional deep forensic self-audit:

1. **Forensic Data Audit (Zero Fabrication):** Fixes 169 off-by-1-day Excel `DATE` typos, flags a verified 1-hour `24,786 MW` recording typo (`2016-07-30 00:00`), measures exact 12-month YoY load levels (`2018–19: 13,909 MW` vs. `2019–20: 13,911 MW`), and exposes **41 duplicated/copied days already present in the raw NTDC test year** (25 copied from ~1 year prior)—reporting every model on **both all 365 days and the 324 clean non-copied days**.
2. **Multi-Seasonal Context Scaling & Fair Benchmarking:** Sweeps zero-shot TSFM lookback history from `168h → 336h → 720h → 1440h` and benchmarks fairly against **Seasonal Naive (168h & 24h)**, **Biseasonal MSTL-ETS (24h+168h)**, **Rolling 365d Raw LightGBM**, and a strong **Validation-Tuned Expanding Residual-Target Quantile LightGBM (`y - lag_24`, tuned strictly on May 2018 – Apr 2019)**.
3. **Artifact-Free Within-Day Spectral Diagnosis:** Quantifies the artificial midnight stitching cliff (`691–821 MW` vs. `481 MW` actual) that biases concatenated Welch PSDs, then evaluates clean **within-day 24h-block FFT power (`<12h`)** comparing median forecasts vs. **Chronos-T5-Small's 50 individual sampled trajectories**.
4. **Probabilistic Peak Risk & Multiple-Testing Rigor:** Evaluates strictly proper `CRPS_core5`, exact 50-sample CRPS, `q90`/`q95` Pinball Loss, `PICP (80%/90%)`, and fixed-denominator `PINAW`, verified via non-overlapping 24-hour block Diebold-Mariano tests with **Holm-Bonferroni** and **7-day Newey-West HAC** adjustments.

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
│   ├── summary_results.csv                               # Full 365-day + Clean 324-day evaluation table
│   ├── summer_peak_results.csv                           # Peak Summer (Jun–Aug 2019) breakdown
│   ├── dm_pvalues_mae.csv                                # Non-overlapping 24h block DM p-values (MAE)
│   ├── dm_pvalues_crps_core5.csv                         # Non-overlapping 24h block DM p-values (CRPS Core-5)
│   ├── dm_pvalues_pinball_q95.csv                        # Non-overlapping 24h block DM p-values (q95 Pinball)
│   ├── dm_holm_hac_robustness.csv                        # Holm-Bonferroni (12 tests) & 7-day HAC robustness table
│   └── audit_report.json                                 # Forensic data audit log (typos, glitch, 41 copied days)
├── figures/
│   ├── fig0_eda_diagnostics.png                          # Classical TSA & baseline spectral EDA
│   ├── fig1_summer_peak_week.png                         # Peak summer week actual vs. forecasts & PIs
│   ├── fig2_welch_psd_spectral.png                       # Artifact-free within-day FFT spectrum & <12h retention
│   ├── fig3_context_scaling.png                          # Multi-seasonal context scaling vs. strong baselines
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
   - In a fresh Colab session (without `predictions/`), it automatically downloads `NTDC_2015_2020.csv` from Zenodo and runs all model tiers end-to-end on the T4 GPU.
   - Set `FORCE_RERUN = True` in Cell 1 to force a clean re-execution even when cached `.npz` files are present.

### Option B — Clone to Your Local Laptop
```bash
git clone https://github.com/Ali-Hassan-18/pakistan-ntdc-tsfm-pilot.git "/media/emperor/New Volume/University/Fifth Semester/Time Series Analysis/Lab/Project"
cd "/media/emperor/New Volume/University/Fifth Semester/Time Series Analysis/Lab/Project"
jupyter notebook Pakistan_NTDC_ZeroShot_TSFM_Pilot.ipynb
```
With `FORCE_RERUN = False` (default), all forensic audits, anti-leakage unit tests, EDA, metrics, within-day spectral FFTs, Holm-adjusted Diebold-Mariano tests, and Figures 0–4 execute live in **~20 seconds** using the verified saved `.npz` predictions.
