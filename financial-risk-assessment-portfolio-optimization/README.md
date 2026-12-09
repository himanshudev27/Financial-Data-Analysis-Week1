# Financial Risk Assessment and Portfolio Optimization

A Python-based financial analytics project measuring downside risk and constructing illustrative long-only portfolios.

**Assets:** AAPL, MSFT, NVDA, AMZN, GOOGL  
**Data:** Yahoo Finance adjusted daily prices, 2021-01-01 to 2026-01-01 (end exclusive)

## Workflow
1. Download, align, and clean market prices.
2. Calculate daily returns, descriptive statistics, and correlations.
3. Calculate historical VaR and CVaR at 95% and 99%, annualized return/volatility, and maximum drawdown.
4. Compare equal-weight, minimum-volatility, and maximum-Sharpe portfolios.
5. Estimate weights on the first 80% of observations and evaluate on the final 20%.
6. Run broad-market, technology-concentration, and recovery scenarios.
7. Save tables, CSVs, and visualizations to outputs/.

## Run
`pip install -r requirements.txt`
`jupyter notebook notebooks/Financial_Risk_Assessment_Portfolio_Optimization.ipynb`

Run all cells in order. Market data is downloaded at runtime. Record execution date and any download warnings.

## Methodology
VaR is expressed as a positive loss threshold: -quantile(returns, 1-confidence). CVaR is the negative average return in the corresponding lower-tail observations. Portfolios are long-only, fully invested, and weights sum to 100%. Optimization uses historical means and covariance estimates. The Sharpe calculation uses a configurable 3% annual risk-free-rate assumption.

## Limitations
The asset universe is concentrated in large-cap technology-oriented companies. Historical estimates are uncertain; correlations can change under stress. Transaction costs, taxes, liquidity, slippage, and rebalancing are excluded. Scenario shocks are deterministic illustrations, not forecasts. Educational use only; not investment advice.
