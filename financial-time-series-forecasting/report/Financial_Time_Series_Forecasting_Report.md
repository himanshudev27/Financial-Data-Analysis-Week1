# Week 2 — Financial Time Series Forecasting

**Prepared by:** Himanshu Raj  
**Assets:** Apple (AAPL), Microsoft (MSFT), NVIDIA (NVDA)  
**Source:** Yahoo Finance via yfinance  
**Period:** 1 January 2021–31 December 2025

## Executive summary
This project extends Week 1 exploratory analysis into sequential forecasting. The notebook downloads adjusted daily closing prices, tests stationarity, compares ARIMA(1,1,1) with damped-trend Exponential Smoothing, evaluates each model on a chronological 30-observation holdout, and generates a 30-trading-observation forecast. Numerical results and graphs must be taken from the executed notebook; no results are fabricated in this report.

## Data and preparation
The data source is Yahoo Finance, accessed with yfinance. The notebook downloads AAPL, MSFT and NVDA from 2021-01-01 to 2026-01-01 (end date exclusive), uses auto-adjusted closing prices, sorts the date index, coerces prices to numeric values, and removes rows where all ticker prices are missing.

## Stationarity
The Augmented Dickey–Fuller test is applied to log-price levels and log returns. A p-value below 0.05 is interpreted as evidence against a unit root at the 5% level. This does not prove predictability; financial return volatility and structural breaks may remain.

## Model selection
- **ARIMA(1,1,1):** applied to log adjusted close. One difference is used to address the non-stationary price level; AR and MA terms provide a compact baseline for short-run dependence.
- **Damped additive Exponential Smoothing:** applied to log prices. Damping moderates trend extrapolation.

These are reproducible baseline models, not claimed optimal specifications.

## Validation and metrics
The final 30 available observations are held out; earlier observations are used for training. Time order is preserved, with no random shuffle. Models are compared using MAE, RMSE and MAPE. Lower values indicate smaller holdout errors, but no metric alone establishes financial usefulness. The notebook selects the lower-RMSE model per ticker for the final forecast.

## Implementation
The accompanying Jupyter notebook contains the complete code. Core model examples:

```python
from statsmodels.tsa.arima.model import ARIMA
fit = ARIMA(np.log(train), order=(1, 1, 1)).fit()
prediction = np.exp(fit.forecast(steps=len(test)))
```

```python
from statsmodels.tsa.holtwinters import ExponentialSmoothing
fit = ExponentialSmoothing(np.log(train), trend='add', damped_trend=True,
    seasonal=None, initialization_method='estimated').fit()
prediction = np.exp(fit.forecast(len(test)))
```

## Results and graphs — populate after execution
Run all cells in Google Colab. Insert the generated ADF table, model_comparison_metrics.csv, validation graphs and future forecast graphs from the `week2_outputs/` folder. Discuss which model has the lowest RMSE for each ticker and whether MAE/MAPE support the same conclusion. Include the execution date and any data retrieval issues. Do not invent numerical findings.

## Critical evaluation and limitations
A single holdout period may not represent future market regimes. The model orders are baseline choices; rolling-origin validation and parameter tuning may improve robustness. ADF results depend on the sample and test assumptions. MAPE has limitations and should be read alongside MAE/RMSE. The future index approximates business days and omits exchange holidays. Forecasts do not incorporate earnings, news, macroeconomic shocks, dividends, liquidity or transaction costs. Prediction intervals and a random-walk benchmark would strengthen future work.

## Conclusion
The workflow demonstrates sourcing, cleaning, stationarity testing, baseline model development, chronological validation, forecast comparison and communication of model risk. Final conclusions must be based on the actual notebook outputs. This is an educational exercise, not investment advice.

## Reproducibility
Open `notebooks/Financial_Time_Series_Forecasting_Week2.ipynb` in Google Colab and run all cells. The notebook installs dependencies, retrieves current Yahoo Finance data, and creates CSVs and PNG charts under `week2_outputs/`.
