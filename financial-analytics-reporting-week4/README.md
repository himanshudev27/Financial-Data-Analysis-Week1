# Financial Analytics Reporting & Presentation — Week 4

This final capstone integrates Week 1 exploratory analysis, Week 2 time-series forecasting and Week 3 risk/portfolio optimization into a professional reporting workflow.

## Deliverables
- `report/Financial_Analytics_Week4_Final_Report.md` — integrated report overview and methodology.
- `report/Financial_Analytics_Week4_Final_Report.docx` — downloadable Word report is provided separately in the submission pack.
- `notebooks/Week4_Reporting_Guide.py` — guide for consolidating generated outputs.
- `requirements.txt` — project dependencies.

## Project integration
- **Week 1 — EDA:** AAPL, MSFT and NVDA; adjusted prices, data quality, returns, volatility, volume, distributions, correlations and IQR outlier screening.
- **Week 2 — Forecasting:** ADF stationarity testing; ARIMA(1,1,1) and damped additive Exponential Smoothing; chronological 30-observation holdout; MAE, RMSE and MAPE.
- **Week 3 — Risk and optimization:** AAPL, MSFT, NVDA, AMZN and GOOGL; historical VaR/CVaR at 95% and 99%; equal-weight, minimum-volatility and maximum-Sharpe portfolios; chronological 80/20 train/test; deterministic stress scenarios.
- **Week 4 — Reporting:** integrated interpretation, visual communication, recommendations, limitations and future research.

## Results integrity
The previous notebooks retrieve market data when executed. No empirical performance metrics, forecast errors, optimized weights or risk values are invented here. Run the notebooks, inspect generated CSV/PNG outputs, and insert measured results into the final DOCX. Conceptual diagrams are not empirical market charts.

## Reproducibility
Run the Week 1, Week 2 and Week 3 notebooks in Google Colab, preserve generated outputs, record execution dates and package versions, and populate the Week 4 results section using actual outputs.

## Tools
Python, Pandas, NumPy, yfinance, Statsmodels, SciPy, Matplotlib, Seaborn and python-docx.

Educational analytics project only; not personalized investment advice.
