# Spatiotemporal Validation & Conformal Calibration for PM2.5 Modeling
A reproducible R research workflow examining how cross-validation design, residual target modeling (`PM25 - PM25_BAQS`), and split-conformal calibration behave under temporal, spatial, and sensor distribution shifts with complete R implementation, dependency specifications, and reproduction instructions for evaluating PM2.5 models under temporal, spatial, and sensor shifts (`random`, `day_blocked`, `chronological`, `road_blocked`, and `sensor_blocked`), residual target modeling (`PM25 - PM25_BAQS`), and split-conformal calibration.
---
## Why This Project Exists

Standard random train/test splits often make air-quality models look far stronger than they are in deployment because nearby timestamps, shared weather regimes, and repeated days leak across folds. 
This project tests:
1. **Generalization under shift:** How random 5-fold cross-validation compares against `day_blocked`, `chronological`, `road_blocked`, and `sensor_blocked` evaluation protocols.
2. **Residual learning:** Whether predicting `PM25 - PM25_BAQS` improves stability over direct `PM25` prediction, especially under temporal shift.
3. **Uncertainty calibration:** Whether split-conformal prediction intervals calibrated on whole blocks (`day_blocked` / `road_blocked`) recover nominal coverage better than random-row calibration.
4. **Temporal distance & seed stability:** How prediction error evolves across time-gap / day-buffer sweeps and across multiple random seeds.

---
## Workflow & Visual Overview

### End-to-End Pipeline
<p align="center">
<img src="workflow/workflow.png" alt="Research Workflow" width="300">
</p>  

## Dependencies & Environment
- **R:** `4.6.2`
- **R Packages:** `randomForestSRC` (`3.10.0`), `ggplot2` (`4.0.4`), and base `parallel`
- **Hardware / Compute:** 2 CPU cores, no GPU required
- **Code:** `notebooks/validation_contribution_R.ipynb` (includes causal past-only lookback features, validation splits, baseline & residual random forest models, split-conformal calibration, time-gap sweeps, and multi-seed checks)

## Random Seeds
- **Primary seed:** `42` (`SEED <- 42`)
- **Multi-seed check (`RUN_SEED_CHECK <- TRUE`):** `42`, `7`, `2024`

## Reproduction Steps
1. Open `notebooks/validation_contribution_R.ipynb` in Google Colab or an R/Jupyter environment and set/verify your input PM2.5 dataset path.
2. Run the setup cell to install/load `randomForestSRC` and `ggplot2` (and record `session_info.txt` in the target output directory).
3. **Smoke test (`SMOKE_TEST <- TRUE`):** Keep `SMOKE_TEST <- TRUE` for a quick end-to-end verification run (`N_TREES = 15`, `GAP_TREES = 10`, outputs written to `outputs_smoke/`).
4. **Full run (`SMOKE_TEST <- FALSE`):** Switch `SMOKE_TEST <- FALSE` (`N_TREES = 1000`, `GAP_TREES = 150`, outputs written to `outputs/`), clear stale files inside `outputs/` (and restart the R session if desired), and execute all cells from top to bottom.
