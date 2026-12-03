# Portfolio Optimization Model

**An end-to-end equity portfolio construction pipeline:** screen the S&P 1500 on ESG and factor quality, value the survivors, then build a constrained portfolio with Black–Litterman and mean-variance optimisation, and test it with a walk-forward backtest.

**Tech:** Python · CVXPY · PyPortfolioOpt · scikit-learn · statsmodels · arch · pandas · yfinance

## Results (sample run)

<img src="portfolio_optimizer/outputs/equity_curve.png" alt="Walk-forward backtest: growth of $1 for the strategy, an equal-weight portfolio and the SPY benchmark, 2022–2025" width="85%">

| Metric | Value |
|---|---|
| Universe after screening | 80 assets → **25 invested**, across 9 sectors |
| Model expected return (annual) | 13.7% |
| Realised return, walk-forward backtest (annual) | **20.7%** |
| Volatility (annual) | 17.1% (backtest) · 21.9% (model) |
| Sharpe / Sortino / Omega | 1.18 / 1.45 / 1.29 |
| Max drawdown | −21.8% |
| Deflated Sharpe ratio | 0.89 |

The SPA / Reality Check test does **not** show the strategy beating an equal-weight portfolio with statistical significance (p ≈ 0.50), so the results are reported as a sample run, not evidence of an edge. Full dashboard: [`portfolio_dashboard.png`](portfolio_optimizer/outputs/portfolio_dashboard.png).

<img src="portfolio_optimizer/outputs/weights_bar.png" alt="Optimised portfolio weights for 25 holdings, led by VOO 15% and bonds 10%" width="70%">

## How it works

```
 1. prescreening/   S&P 1500 universe ─► ESG filter ─► factor scores (value, quality, profitability, momentum)
                                                              │
 2. valuation/      DCF + comparables ─► risk models (CAPM, APT, factor models) ─► trading-cost model
                                                              │
 3. portfolio_optimizer/                                      ▼
        Ledoit–Wolf covariance · Bayes–Stein mean shrinkage · Black–Litterman views (Idzorek confidence)
                                                              │
        Constrained MVO (CVXPY): sector caps, per-name limits, turnover cap,
        tracking-error target, dividend-income floor
                                                              │
        Semiannual rebalance · walk-forward backtest vs SPY and 1/N
        PMPT metrics (Sortino, Omega) · Deflated Sharpe · SPA test · Monte Carlo NAV projection
```

## Repository layout

| Folder | What it does |
|---|---|
| [`prescreening/`](prescreening) | ESG data scraping and filtering, financial-factor collection and normalisation, factor tilts |
| [`valuation/`](valuation) | DCF and comparables valuation, risk-model comparison (APT and others), technical-analysis strategy (explored, not used in the final portfolio), trading-cost model |
| [`portfolio_optimizer/`](portfolio_optimizer) | Black–Litterman + constrained MVO, backtest, metrics, Monte Carlo and reporting. Has its own [README](portfolio_optimizer/README.md) |
| [`etfs/`](etfs) | ETF metric scraping and simulated ETF allocations |

## Run it

```bash
git clone https://github.com/kuroi-usagi/portfolio-optimization-model.git
cd portfolio-optimization-model
pip install -r requirements.txt
cd portfolio_optimizer

# One-shot optimisation for a date
python run_pipeline.py --mode optimize --asof 2025-10-23

# Semiannual walk-forward backtest
python run_pipeline.py --mode backtest --start 2015-01-01 --end 2025-01-01
```

Constraints and assumptions live in [`portfolio_optimizer/config.yml`](portfolio_optimizer/config.yml); Black–Litterman views live in [`views.yaml`](portfolio_optimizer/views.yaml).

> Educational project. Nothing here is investment advice.
