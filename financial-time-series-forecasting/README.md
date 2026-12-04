# Week 2 — Financial Time Series Forecasting

Continues the Week 1 AAPL, MSFT and NVDA analysis.

## Run
1. Open the notebook in Google Colab.
2. Run all cells; dependencies install and adjusted daily prices download from Yahoo Finance.
3. Review ADF stationarity tests, holdout model metrics and forecast charts.
4. Download `week2_outputs/` and upload the generated CSVs and PNGs to this folder.
5. Complete the Word report using actual outputs; do not invent results.

## Methods
ADF tests on log prices and log returns; ARIMA(1,1,1); damped-trend Exponential Smoothing; chronological 30-observation holdout; MAE, RMSE and MAPE; 30-observation future forecast.

Data are retrieved live and results can vary by execution date. The forecast date index approximates trading days and does not include exchange holidays. Educational use only, not investment advice.
