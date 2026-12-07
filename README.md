# Spatiotemporal Validation & Conformal Calibration for PM2.5 Modeling
A reproducible R research workflow examining how cross-validation design, residual target modeling (`PM25 - PM25_BAQS`), and split-conformal calibration behave under temporal, spatial, and sensor distribution shifts.
---
## Why This Project Exists

Standard random train/test splits often make air-quality models look far stronger than they are in deployment because nearby timestamps, shared weather regimes, and repeated days leak across folds. This project tests:

1. **Generalization under shift:** How random 5-fold cross-validation compares against `day_blocked`, `chronological`, `road_blocked`, and `sensor_blocked` evaluation protocols.
2. **Residual learning:** Whether predicting `PM25 - PM25_BAQS` improves stability over direct `PM25` prediction, especially under temporal shift.
3. **Uncertainty calibration:** Whether split-conformal prediction intervals calibrated on whole blocks (`day_blocked` / `road_blocked`) recover nominal coverage better than random-row calibration.
4. **Temporal distance & seed stability:** How prediction error evolves across time-gap / day-buffer sweeps and across multiple random seeds.

---
## Workflow & Visual Overview

### End-to-End Pipeline
Replace the image path below with your actual workflow diagram file name:

![Research Workflow](assets/workflow.png)

1. **Configure & Seed (`SMOKE_TEST`, `N_TREES`, `GAP_TREES`, `ALPHA`):** Set fast check parameters (`SMOKE_TEST <- TRUE`) or full experiment settings (`SMOKE_TEST <- FALSE`).
2. **Partition Data by Protocol:** Evaluate models under `random`, `day_blocked`, `chronological`, `road_blocked`, and `sensor_blocked` splits.
3. **Fit & Benchmark Models:** Compare `RF-direct` and `RF-residual` against `BAQS-only`, `Static-mean`, and `Linear` baselines.
4. **Calibrate & Sweep:** Run split-conformal interval calibration (`random` vs. `blocked`), time-gap / multi-day buffer sweeps, and multi-seed checks.
5. **Export Summaries & Figures:** Save metrics tables and diagnostic plots to `outputs/` (or `outputs_smoke/` during smoke runs).
---
