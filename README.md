# Financial Data Acquisition & Exploratory Data Analysis

**Week 1 Internship Project** — Python, Pandas, NumPy, Matplotlib, Seaborn, yfinance

## Objective
Acquire historical stock-market data, assess data quality, clean and transform the data, and explore price trends, returns, volatility, volume, correlations, and potential outliers.

## Dataset
- Tickers: Apple (AAPL), Microsoft (MSFT), NVIDIA (NVDA)
- Period: 2021-01-01 to 2026-01-01 (end date exclusive)
- Source: [Yahoo Finance](https://finance.yahoo.com/)
- Retrieval library: [yfinance](https://ranaroussi.github.io/yfinance/)

## Run in Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** and upload `notebooks/Financial_Data_Analysis_Week1.ipynb`.
3. Run all cells from top to bottom.
4. Review generated tables and charts.
5. Download the generated `data/` and `visualizations/` outputs from Colab and add them to this repository.

## Project structure
- `notebooks/` — executable analysis notebook.
- `report/` — methodology and report framework.
- `data/` — generated CSV outputs (created when notebook is run).
- `visualizations/` — generated charts (created when notebook is run).
- `requirements.txt` — Python dependencies.

## Important notes
Market data is downloaded live when the notebook runs and may be revised or temporarily unavailable. The notebook uses adjusted closing prices, avoids blindly forward-filling missing data before return calculations, and flags IQR outliers for investigation rather than automatically deleting them. No numerical findings are claimed until the notebook is executed and its outputs are checked. This is educational analysis, not investment advice.


## Week 2 — Financial Time Series Forecasting
The Week 2 extension is available in [`week2/`](week2/). It compares ARIMA(1,1,1) and damped Exponential Smoothing on AAPL, MSFT and NVDA, using stationarity tests and chronological holdout metrics. Open the notebook in Google Colab and run it to generate current data outputs and forecast charts. See the [Week 2 README](week2/README.md).
