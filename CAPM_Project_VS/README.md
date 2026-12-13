# CAPM analysis of ten US stocks

This learning project compares market exposure across **AAPL, JPM, JNJ, XOM, PG, AMZN, CAT, GOOGL, NEE and PLD**, diagnoses regression residuals and examines rolling beta. The selected large-cap firms span several industries; they are not ten distinct sectors or a representative market sample.

## Data and method

- **Prices:** Yahoo Finance via `yfinance`; daily `Close`, `auto_adjust=True`. Market proxy: `^SP500TR`, the S&P 500 Total Return Index.
- **Risk-free rate:** FRED [DGS3MO](https://fred.stlouisfed.org/series/DGS3MO) via `pandas_datareader`, approximated as annual percentage yield / 100 / 252.
- **Preparation:** simple returns with `pct_change(fill_method=None)`; align rates, retain common complete rows, subtract the daily risk-free rate. Returns and alpha are stored as decimals.
- **Regression:** `stock_excess = alpha + beta * market_excess + residual`. OLS coefficients/R²; Newey–West HAC(5) uncertainty, correction enabled, normal-reference tests (`use_t=False`). Nominal 5% tests: alpha = 0, beta = 0 and beta = 1.
- **Diagnostics:** Ljung–Box at lag 5, robust Breusch–Pagan and Jarque–Bera. Rolling beta = rolling covariance / market variance, equivalent to an OLS slope with intercept.

## Notebook workflow

Launch from the project root or `notebooks/`, select the environment below, and run cells in order. The notebooks run independently.

1. **`notebooks/capm_10_stocks_250_day.ipynb`** downloads prices from 1 October 2024 (end: 3 November 2026, exclusive), cleans and aligns data, retains 250 complete observations, estimates regressions, diagnoses residuals, plots and exports. Saved sample: **31 October 2025–2 November 2026**.
2. **`notebooks/capm_rolling_beta_5y.ipynb`** downloads a buffer from 1 October 2021 and analyses **3 November 2021–2 November 2026**: **1,245 return rows**, yielding **996** valid 250-observation and **1,121** valid 125-observation betas. Sensitivity comparisons use **996 matching dates**.

Both saved notebooks contain executed outputs without saved errors, despite stale prose saying downloads were not executed. Re-running download/export cells overwrites the corresponding CSV snapshots. Charts display inside the notebooks.

## Setup

The saved kernel is **Python 3.15.2** (`.venv315`). The existing environment was used to verify the statistics. To create a separate environment:

```bash
cd /Users/clara/Documents/CAPM_Project_VS
python3.15 -m venv .venv-reproduce
source .venv-reproduce/bin/activate
python -m pip install -r requirements-py3.15.txt
python -m pip install jupyterlab
python -m ipykernel install --user --name capm-reproduce --display-name "CAPM reproduce"
python -m jupyterlab
```

Select **CAPM reproduce** in Jupyter or VS Code. Core dependencies: pandas, NumPy, yfinance, pandas-datareader, matplotlib, SciPy and statsmodels. The older `requirements.txt` omits SciPy and statsmodels; use `requirements-py3.15.txt` for this kernel. A clean installation of the pinned environment was not tested. Live execution needs Yahoo Finance and FRED access.

## Outputs

| Location | Contents |
| --- | --- |
| `data/raw/*adjusted_prices.csv` | Separate adjusted-price snapshots |
| `data/processed/*excess_return_data.csv` | Returns, aligned `rf_daily`, stock and market excess returns |
| `outputs/results/capm_10_stocks_regression_results.csv` | Full coefficients, HAC SEs/CIs, p-values, R² and diagnostic decisions |
| `outputs/results/capm_rolling_5y_beta_{125,250}_day.csv` | Rolling series; incomplete initial windows are blank |
| `outputs/results/capm_rolling_5y_beta_summary.csv` | Latest betas, means, SDs and ranges |
| `outputs/results/capm_rolling_5y_window_sensitivity.csv` | Matched-date differences and correlations |
| `outputs/diagnostics/*missing_data_audit.csv` | Removed dates; `True` identifies missing fields |
| `CAPM_Research_Report.pdf` / `.docx` | Exactly three pages of results, interpretation, limitations and reflection |

`src/` and `reports/` are empty; `README_VS.md` is an empty legacy file. Existing Word notes provide mentoring context.

## Findings and limits

XOM alone has individually significant alpha (daily **+0.200%, p = 0.0278**). Seven betas differ from zero; JNJ, PG and NEE do not. All ten differ from one at nominal 5%. CAT has the highest beta (**1.875**) and R² (**35.64%**); NEE, PG and JNJ have extremely weak market-only fits (**0.18%, 0.33%, 1.15%**). Diagnostics flag serial correlation for NEE, heteroskedasticity for PG and non-normality for all except XOM.

- Missing `rf_daily` removes **nine dates** from the five-year sample, including **two** inside the main sample. Forward reindexing does not fill existing FRED NaNs. Windows count complete rows, not consecutive exchange sessions.
- The market proxy, approximate risk-free return, single factor and selected universe restrict interpretation. Low R² does not mean low total risk or directly reject CAPM pricing. HAC and valid inference do not establish an economic mechanism.
- Original tests are unadjusted for multiplicity. The report adds a Bonferroni check across ten alphas: XOM adjusted p ≈ **0.278**, so none survives that correction.
- Rolling estimates overlap. Their SD is curve dispersion, not a coefficient standard error; their mean is not a five-year regression beta. No formal break, cross-stock beta-difference or causal event test was run.

## Reproduce the saved results

The deliverable audit recomputed all numeric regression statistics and both rolling-beta series from saved returns: they matched exactly. Price-to-return and excess-return calculations also matched. Live vendor data and the original FRED series were not independently revalidated; only the aligned daily rate is saved.

For an offline snapshot rerun, keep imports/settings, skip download/preparation cells, and load the relevant processed CSV into `data` using `pd.read_csv(path, index_col=0, parse_dates=True)`. Continue from **CREATE RESULTS STORAGE** in the main notebook or **CALCULATE 250- AND 125-OBSERVATION ROLLING BETAS** in the extension. Skip export cells to preserve the originals.

Fresh downloads may revise prices. The two saved snapshots already differ slightly on shared stock returns (maximum about **3.34 × 10⁻⁷**), explaining tiny differences between final static and rolling betas. Preserve CSVs, notebooks and dependency files together when sharing. Verified **30 November 2026**.
