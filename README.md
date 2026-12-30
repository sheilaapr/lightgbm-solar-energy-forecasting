
# Photovoltaic Energy Forecasting Using LightGBM

## Overview

This project investigates ten-minute photovoltaic energy forecasting
using LightGBM and hourly meteorological data from Open-Meteo.

The study also evaluates temporal resolution mismatch,
target normalization sensitivity, and prediction error patterns.

## Research Information

- Researcher: Sheila Apriliani Putri
- Institution: UIN Maulana Malik Ibrahim Malang
- Study Period: September 5–10, 2026
- Forecast Horizon: 10 minutes
- Algorithm: LightGBM
- Weather Data: Open-Meteo

## Methodology

1. Data collection and synchronization
2. Data preprocessing
3. Feature engineering
4. Time series cross-validation
5. LightGBM training and evaluation
6. Target normalization and temporal boundary analysis
7. Additional prediction error analysis

## Research Results

| Metric | Original Model | Strict Temporal Boundary |
|---|---:|---:|
| MAE (Wh) | 1.3997 | 1.4152 |
| RMSE (Wh) | 2.1763 | 2.1983 |
| R² | 0.7337 | 0.7283 |
| MAPE (%) | 57.6436 | 55.7937 |

## Notebook Structure

- Notebooks 00–07: Main undergraduate thesis research.
- Notebook 08: Supplementary journal article analysis.

Notebook 08 uses existing research data and prediction outputs
without retraining or modifying the original LightGBM model.

## Technologies

- Python
- Google Colaboratory
- Pandas
- NumPy
- LightGBM
- Scikit-learn
- Matplotlib

## Data Availability

Access to the recorded greenhouse dataset is subject to
the permission of the data owner.

## Limitations

The findings are specific to the selected observation period.
The study does not establish real-time forecasting performance
or generalizability across other sites and seasons.

## Author

Sheila Apriliani Putri
