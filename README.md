# Predictive Analytics Using Historical Data

Forecasting monthly retail sales trends using historical order data, built and evaluated in Google Colab.

## Overview

This project builds a predictive model to forecast future sales trends based on historical order data from a retail superstore. The workflow covers data cleaning, feature engineering, model training, accuracy evaluation, and visualization of actual vs. predicted results.

## Dataset

- **Source:** [Superstore Sales Dataset](https://www.kaggle.com/datasets) (Kaggle)
- **Size:** 9,800 order-level records (Jan 2015 onward)
- **Key fields used:** `Order Date`, `Sales`

Order-level data was aggregated into total monthly sales to smooth out daily noise and reveal the underlying trend.

## Approach

1. **Data Cleaning** — Parsed and standardized date formats; verified no missing values in key columns.
2. **Aggregation** — Grouped order-level sales into monthly totals.
3. **Feature Engineering:**
   - `time_index` — sequential month number, to capture overall trend
   - `month_of_year` — to help the model learn seasonal patterns
4. **Train/Test Split** — Chronological split, holding out the final 6 months for testing (no data leakage from the future).
5. **Modeling:**
   - **Linear Regression** (baseline)
   - **Random Forest Regressor** (final model)
6. **Evaluation** — MAE, RMSE, and R² on the held-out test months.
7. **Visualization** — Actual vs. predicted monthly sales plotted over time.

## Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | ~$25,922 | ~$31,363 | -0.96 |
| **Random Forest** | **~$14,721** | **~$17,586** | **0.38** |

Linear Regression underperformed a naive average-based guess, failing to capture seasonal variation in sales. Switching to a Random Forest Regressor with the added `month_of_year` feature significantly improved accuracy, with the model capturing the overall upward trend in the test period.

## Tech Stack

- Python
- pandas — data cleaning and aggregation
- scikit-learn — Linear Regression, Random Forest, evaluation metrics
- matplotlib — visualization
- Google Colab — development environment

## Limitations & Future Work

- Dataset spans only ~30 months, limiting how much seasonal pattern the model can learn
- Could be improved with more years of historical data, holiday/promotion indicators, or category-level breakdowns instead of forecasting total sales alone

## How to Run

1. Clone this repository
2. Open `predictive_analytics.ipynb` in Google Colab or Jupyter
3. Ensure the dataset (`train.csv`) is available in a `data/` folder
4. Run all cells in order

## Author

Vikas Ediga
