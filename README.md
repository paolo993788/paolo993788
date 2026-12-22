# Paolo Pajo

<div align="justify">

I develop and validate quantitative models for derivatives, systematic strategies, longevity risk and public finance. The projects combine C++17 numerical engines with Python analysis and Jupyter notebooks, mostly on official data (European Central Bank, Eurostat, Federal Reserve, IMF and OECD). Selected calculations have independent R cross-checks.

## Selected research

| Project | Research focus | Case study and main result |
| :--- | :--- | :--- |
| **[Quantitative Finance](https://github.com/paolo993788/Quantitative-finance)**<br>[![CI](https://github.com/paolo993788/Quantitative-finance/actions/workflows/ci.yml/badge.svg)](https://github.com/paolo993788/Quantitative-finance/actions/workflows/ci.yml) | Derivatives pricing and hedging, market risk, and interest-rate risk | **[Pricing and hedging an exporter’s FX option](https://github.com/paolo993788/Quantitative-finance/blob/main/notebooks/case_studies/fx_option_desk_hedging.ipynb)**<br>Hedged every day, a six-month EUR/USD option still carries a 97.5% expected shortfall about four times larger with GARCH dynamics or historical shocks than with constant volatility. |
| **[Algorithmic Trading](https://github.com/paolo993788/Algorithmic-trading)**<br>[![CI](https://github.com/paolo993788/Algorithmic-trading/actions/workflows/ci.yml/badge.svg)](https://github.com/paolo993788/Algorithmic-trading/actions/workflows/ci.yml) | Systematic strategies, execution, portfolio construction and backtest validation | **[Investment committee review of a two-strategy fund](https://github.com/paolo993788/Algorithmic-trading/blob/main/notebooks/case_studies/multi_strategy_investment_committee.ipynb)**<br>Trend following and WTI-Brent relative value earn a Sharpe ratio of 0.50 in 2013-2025, but the deflated Sharpe ratio is 0.31 after 184 research trials: by criteria fixed in advance, the decision is no-go. |
| **[Actuarial Mathematics](https://github.com/paolo993788/Actuarial-mathematics)**<br>[![CI](https://github.com/paolo993788/Actuarial-mathematics/actions/workflows/ci.yml/badge.svg)](https://github.com/paolo993788/Actuarial-mathematics/actions/workflows/ci.yml) | Mortality modelling, annuity valuation, Solvency II and longevity hedging | **[Pension buy-in pricing and capital requirements](https://github.com/paolo993788/Actuarial-mathematics/blob/main/notebooks/case_studies/pension_buy_in_pricing.ipynb)**<br>The premium for an illustrative fund with 1,500 pensioners is 106.9% of the best estimate and 1.12 times the book value on a period table, mostly because of future mortality improvements. |
| **[Italian Public Debt](https://github.com/paolo993788/Italian-public-debt)**<br>[![CI](https://github.com/paolo993788/Italian-public-debt/actions/workflows/ci.yml/badge.svg)](https://github.com/paolo993788/Italian-public-debt/actions/workflows/ci.yml) | Debt history since 1968, fiscal sustainability and sovereign spreads | **[Stochastic debt sustainability and policy scenarios](https://github.com/paolo993788/Italian-public-debt/blob/main/notebooks/sustainability/04_debt_sustainability_and_policy_options.ipynb)**<br>With no policy change the debt is still about 136% of GDP in 2035. Improving the primary balance by 0.5 points of GDP a year for seven years lowers the risk of ending above the 2025 ratio from 49% to 13%. |

## Methods and software

- **Numerical methods** — Monte Carlo, finite differences, Fourier pricing, volatility and mortality models, Kalman filtering, bootstrap tests, optimisation and panel econometrics.
- **Software** — Python, C++17, R, NumPy, SciPy, pandas, pybind11, Matplotlib and Jupyter.
- **Validation** — analytical or published benchmarks, independent reference implementations, empirical backtests with stated execution assumptions, and C++ sanitizers. GitHub Actions runs the tests and executes every Python notebook.

[LinkedIn](https://www.linkedin.com/in/paolopajo) · [All repositories](https://github.com/paolo993788?tab=repositories)

</div>
