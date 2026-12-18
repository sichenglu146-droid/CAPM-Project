# CAPM Study of Ten U.S. Stocks

## Description

This project estimates how ten selected U.S. stocks co-move with the S&P 500 Total Return Index using the Capital Asset Pricing Model (CAPM). It compares market betas and alphas, checks regression residuals, and describes how beta estimates vary across rolling windows. The work is a focused student analysis, not a representative sample of the U.S. stock market.

## Requirements

- Python 3.15.2.
- Pinned packages in `requirements-py3.15.txt`, including pandas, NumPy, yfinance, pandas-datareader, statsmodels, SciPy, Matplotlib, and Jupyter.
- Internet access for Yahoo Finance price data and FRED's DGS3MO three-month Treasury yield.

## Installation

From the project directory, create a Python environment and install the project dependencies:

```sh
python3.15 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-py3.15.txt
python -m pip install jupyterlab
jupyter lab
```

## Usage

Run either notebook from its first cell, in sequence:

1. `notebooks/capm_10_stocks_250_day.ipynb` downloads adjusted prices for ten stocks and `^SP500TR`, calculates simple returns and excess returns, selects 250 complete common observations, estimates CAPM regressions with Newey–West HAC uncertainty, and runs residual diagnostics.
2. `notebooks/capm_rolling_beta_5y.ipynb` uses the same stocks and return convention over 2021-11-03 to 2026-11-02, and compares 250- and 125-observation rolling betas on their overlapping dates.

For example, the main notebook writes `outputs/results/capm_10_stocks_regression_results.csv` with alpha, beta, R-squared, confidence intervals, p-values, and residual checks. The rolling notebook writes beta time series, beta summaries, and a window-sensitivity table. Both notebooks display charts and tables as they run. The project also includes a PDF and editable Word report.

## Project structure

- `data/raw/` — adjusted-price snapshots used by each notebook.
- `data/processed/` — aligned returns, risk-free-rate values, and stock and market excess returns.
- `notebooks/` — main 250-observation CAPM analysis and five-year rolling-beta extension.
- `outputs/results/` — regression results and rolling-beta outputs.
- `outputs/diagnostics/` — missing-data audits for both analyses.
- `CAPM_Research_Report.pdf` and `CAPM_Research_Report.docx` — project results and interpretation.
- `requirements-py3.15.txt` — pinned package versions for the Python 3.15 environment.

## Known issues

- DGS3MO is converted to an approximate daily rate as `annual yield / 100 / 252` and forward-filled onto price dates. This is a simplifying convention, not an exact daily Treasury holding-period return.
- Missing risk-free-rate observations remove dates from the common sample. The rolling notebook uses complete rows, which are not guaranteed to be consecutive exchange sessions.
- The main tests use nominal 5% thresholds without a multiple-testing adjustment. Results should be interpreted with this and the ten-stock selection in mind.


## Credits

Project author: Sicheng Lu.
Price data: Yahoo Finance through `yfinance`; risk-free-rate data: FRED through `pandas-datareader`. 