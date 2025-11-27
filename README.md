# Lohum-Battery-Analysis

Lohum Battery Analytics Assignment

This repository contains my complete solution to the Lohum  Machine Learnin assignment. The project involves analysis of Li-ion cell data from three OEMs, interpretation of an unknown feature, performance comparison across OEMs, and machine-learning models for estimating State of Health (SOH) and State of Power (SOP).

The workflow includes data loading, cleaning, exploratory analysis, feature interpretation, OEM-level comparisons, and predictive modeling.

Project Structure:

Lohum-Battery-Analysis/
│
├── notebooks/
│   └── Lohum.ipynb
│
├── README.md

Dataset Overview

Each OEM provides 10 text files of time-series data for 256 cells. Each file contains 12 raw columns:

1) id1

2) cell

3) step

4) id2

5) count

6) timestamp (string)

7) time in minutes

8) voltage (V)

9) current (I)

10) discharge capacity (Q_dis)

11) feature 10 (unknown)

12) power (P)

Two additional columns (OEM and filename) are added during data loading.

Objective 1 - Understanding Feature 10

Feature 10 was analyzed using correlation and time-series shape comparisons.

Key observations:

1) Correlation between feature 10 and discharge capacity (Q_dis) is approximately 0.998.

2) Temporal evolution of feature 10 matches capacity curves across all OEMs.

Conclusion: Feature 10 is a derived or smoothed form of discharge capacity.

Objective 2.1 - Within-OEM Variation

For each OEM, the following per-cell summary metrics were computed:

1) Final discharge capacity (Q_final)

2) Total discharge energy (E_wh)

3) Average discharge voltage (V_mean)

4) Minimum discharge current (I_min)

5) Final feature 10 value (feat10_final)

Boxplots and summary statistics reveal consistency and variability within each OEM. Lower spread indicates more uniform cell performance.

Objective 2.2 - Across-OEM Comparison

Across-OEM comparisons using boxplots and scatter plots identify differences in:

1) Median discharge capacity and energy

2) Performance consistency

3) Voltage and current behavior under discharge

4) Testing protocol characteristics

Each OEM shows a distinct performance profile based on these metrics.

Objective 3 - SOH and SOP Estimation Models

Definitions:

1) SOH : actual discharge capacity / rated capacity

2) SOP : actual delivered energy or power / rated power

Rated capacity and rated power were estimated using the 95th percentile of Q_final and E_wh for each OEM.

Features used for modeling:

1) Q_final

2) E_wh

3) V_mean

4) I_min

5) feat10_final

Models:

RandomForestRegressor evaluated using 5-fold cross-validation and metrics of RMSE, MAE and MAPE

Typical results:

1) SOH: RMSE ≈ 0.02–0.03, MAPE ≈ 2–4%

2) SOP: RMSE ≈ 0.03–0.04, MAPE ≈ 3–5%

Feature importance shows that SOH is dominated by Q_final and E_wh, while SOP is driven mainly by energy- and power-related characteristics.

HOW TO RUN

1) Upload dataset to Google Drive using the structure:

MyDrive/Lohum ML Assignment/Assignment Data/
    OEM_A/
    OEM_B/
    OEM_C/


2) Open the notebook (Lohum.ipynb) in Google Colab.

3) Run all cells to reproduce the complete analysis and modeling workflow.
