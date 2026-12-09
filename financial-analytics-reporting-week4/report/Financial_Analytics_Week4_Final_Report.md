# Week 4 — Financial Analytics Reporting and Presentation

**Prepared by:** Himanshu Raj  
**Project repository:** https://github.com/himanshudev27/Financial-Data-Analysis-Week1

## Executive summary
This capstone consolidates a four-stage financial analytics workflow. Week 1 established data acquisition, validation and exploratory analysis. Week 2 extended the work to stationarity testing and baseline time-series forecasting. Week 3 added downside-risk measurement, constrained portfolio optimization, chronological out-of-sample assessment and deterministic stress scenarios. Week 4 integrates these components into a stakeholder-oriented narrative.

The selected assets are AAPL, MSFT and NVDA for EDA and forecasting, expanding to AMZN and GOOGL for portfolio risk and optimization. Historical adjusted prices are sourced from Yahoo Finance through yfinance for 1 January 2021 to 31 December 2025 (download end date exclusive).

## 1. Methodology synthesis

### Week 1 — Exploratory data analysis
Inspect downloaded data structure, types, missing values and duplicate dates. Prepare adjusted closing prices and calculate daily simple returns. Summarize annualized historical mean return and volatility using the 252-trading-day convention. Visualize adjusted-price trends, normalized performance, trading volume, return distributions and correlations. Apply the IQR rule to flag potential return outliers for investigation rather than automatically deleting them.

### Week 2 — Time-series forecasting
Apply the Augmented Dickey–Fuller test to log-price levels and log returns. Compare ARIMA(1,1,1) with damped additive Exponential Smoothing on log prices. Preserve chronology by using the final 30 observations as a holdout set. Compare MAE, RMSE and MAPE and inspect actual-versus-predicted charts. The lower-RMSE model is the baseline for the notebook's 30-observation forecast, but all metrics should be considered.

### Week 3 — Risk and portfolio optimization
Calculate historical VaR and CVaR at 95% and 99% confidence, alongside annualized return, annualized volatility, Sharpe ratio and maximum drawdown. Compare equal-weight, minimum-volatility and maximum-Sharpe portfolios. Optimized portfolios are long-only and fully invested, using SciPy SLSQP and a configurable 3% annual risk-free-rate assumption. Estimate weights on the earliest 80% of observations and evaluate on the latest 20%. Run broad-market, technology-concentration and partial-recovery hypothetical scenarios.

## 2. Visualization plan
Include actual notebook outputs for:
1. Adjusted-price and normalized-performance trends.
2. Return distributions and correlation heatmap.
3. Forecast validation overlays and model comparison metrics.
4. VaR/CVaR and supporting risk metric comparison.
5. Portfolio allocation weights and out-of-sample performance.
6. Hypothetical stress-scenario outcomes.

Every figure should have a descriptive title, labelled axes, units, legend and a short interpretation. Conceptual workflow diagrams are not measured market results.

## 3. Integrated interpretation
Descriptive analytics explains observed historical behaviour. Forecasting provides conditional short-horizon estimates whose accuracy must be assessed on unseen data. Risk measures characterize historical downside outcomes, while portfolio optimization translates estimated return and covariance inputs into constrained allocations. These methods are complementary: no single forecast, risk metric or optimized weight is sufficient to establish a sound investment decision.

## 4. Results to populate after execution
Record the actual execution date, observation counts, missing-value checks, most/least volatile asset, strongest return correlation, ADF outcomes, holdout MAE/RMSE/MAPE, VaR/CVaR, portfolio weights, test-period metrics and scenario returns. Attach the exact generated tables and plots. If a result is unavailable, state that it was not calculated. Do not invent values.

## 5. Strategic recommendations
- Compare optimized portfolios with equal-weight and a suitable market benchmark.
- Use rolling-origin or walk-forward validation rather than relying on a single holdout.
- Report VaR and CVaR together and explain their historical limitations.
- Monitor concentration and apply realistic position or sector constraints where appropriate.
- Expand stress testing to changing correlations, volatility spikes and asset-specific events.
- Incorporate transaction costs, taxes, liquidity, slippage and rebalancing assumptions.
- Compare forecasts with a naïve/random-walk baseline and assess economic usefulness after costs.
- Preserve data snapshots, timestamps, package versions, assumptions and generated outputs for reproducibility.

## 6. Limitations and responsible use
Historical returns do not guarantee future performance. The universe is small and technology-heavy. VaR/CVaR depend on the sample and may fail during structural breaks. Mean-variance optimization is sensitive to estimated means and covariances. Baseline forecasting models omit news, earnings and macroeconomic drivers. Deterministic stress scenarios are assumptions, not forecasts or probability estimates. This is an educational project, not personalized investment advice.

## 7. Conclusion
The project demonstrates an end-to-end workflow covering financial data acquisition, cleaning, exploratory analysis, forecasting, downside-risk measurement, constrained portfolio optimization and stakeholder communication. Future improvements should prioritize actual output integration, rolling validation, benchmark comparison, realistic implementation costs and reproducible reporting.

## References
- Yahoo Finance — https://finance.yahoo.com/
- yfinance — https://ranaroussi.github.io/yfinance/
- Pandas — https://pandas.pydata.org/docs/
- NumPy — https://numpy.org/doc/
- Statsmodels — https://www.statsmodels.org/
- SciPy — https://docs.scipy.org/doc/scipy/
- Matplotlib — https://matplotlib.org/stable/
- Seaborn — https://seaborn.pydata.org/

Educational analytics project only; not personalized investment advice.
