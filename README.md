# Workforce Demand Prediction

Forecast labor hours by ZIP code using LightGBM and time-series features.

## Overview

This project predicts weekly labor hours demand across 323 ZIP codes using historical build/service data from 2022-2025. It leverages gradient boosting (LightGBM) with lag features, rolling averages, and regional context to handle varying data availability per ZIP.

## Features

- **Weekly aggregation**: Combines daily records into weekly labor hours per ZIP
- **Lag features**: 1, 4, 8, 13-week historical patterns
- **Rolling averages**: 4 and 8-week smoothing to reduce noise
- **Time features**: Year, month, week-of-year for seasonality
- **Categorical features**: ZIP, Region, District for cross-learning
- **Tiered approach**: Handles sparse ZIPs using regional context

## Data

- **Source**: Excel file with multiple sheets (2022-2025 line items)
- **Records**: 1.5M+ rows, 453K with ZIP + Build Time
- **323 unique ZIP codes** with varying data availability

## Model

- **Algorithm**: LightGBM (gradient boosting)
- **Validation**: Last 8 weeks held out for testing
- **Metrics**: MAE, RMSE, R², MAPE

## Requirements

```bash
pip install pandas openpyxl lightgbm scikit-learn matplotlib
```

## Usage

Run the Jupyter notebook `zip.ipynb` sequentially:
1. Load data from all Excel sheets
2. Analyze null values and data availability per ZIP
3. Visualize trends for top ZIPs
4. Engineer features and train model
5. Evaluate performance

## Results

- **Test MAE**: ~310 hours
- **Test R²**: 0.22
- **Feature importance**: Lag features dominate (especially lag_1_week)

## Future Improvements

- Add external features (holidays, weather, economic indicators)
- Try monthly aggregation for smoother predictions
- Experiment with Prophet or SARIMAX for high-volume ZIPs
- Handle recent trend changes with adaptive models

## Author

Built for labor forecasting and workforce planning analysis.

