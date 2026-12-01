# S&P 500 Volatility vs Returns

How does short-term volatility in the S&P 500 relate to returns over the same period and over the following 20 days? Can the relationship be traded? This was a course assignment in systematic investing. It uses daily S&P 500 index closes from 1960 to 2000. The analysis is in a Python notebook and an Excel solution workbook, with a short written report.

## What I did

All of the Python work is in `SNP500-Volatility-Vs-Returns.ipynb`.

1. **Indicators.** From daily closes (10,323 rows, 1960-01-04 to 2000-12-29):
   - daily % change and 20-day rolling volatility
   - previous 20-day return and next 20-day return
2. **Normalization.** Z-scored each indicator against the previous 250 days' rolling mean and standard deviation, shifted one day so today's value is not part of its own baseline. This gives `zvol20`, `zret20` (past return) and `zfret20` (forward return). After dropping warm-up rows, 10,033 observations remain.
3. **Quintiles.** Split `zvol20` into quintiles. Compared the average `zret20` (concurrent) and `zfret20` (lead-lag) in each quintile.
4. **Shorter windows.** Repeated the correlation and lead-lag plots with 10-day and 5-day windows.
5. **Trading rules**, using the previous day's `zvol20`:
   - Long only: enter when yesterday's `zvol20` is in the top quintile. Exit once 20 days pass with no new signal. Reported total return, win rate, average win and loss, and an information ratio (mean / standard deviation of trade returns).
   - Short only: short when yesterday's `zvol20` is at or above 1.5, with the same 20-day exit.
   - Variants:
     - hold 20 days with no overlapping trades, for each quintile cut-off
     - put 5% of capital into each signal for 20 days
     - hold for one day after each signal

## Results

From the saved outputs of `SNP500-Volatility-Vs-Returns.ipynb`:

**Concurrent correlation between normalized volatility and normalized past return**

| Window | corr(zvol, zret) |
|---|---|
| 20 days | -0.239 |
| 10 days | -0.187 |
| 5 days | -0.112 |

**Average by `zvol20` quintile (20-day window)**

| Quintile | Mean zvol20 | Mean zret20 |
|---|---|---|
| 1 (lowest volatility) | -1.254 | 0.137 |
| 2 | -0.663 | 0.076 |
| 3 | -0.198 | 0.058 |
| 4 | 0.449 | -0.063 |
| 5 (highest volatility) | 2.073 | -0.442 |

Higher-than-usual volatility comes with weaker returns over the same 20 days, and the effect is strongest in the top quintile. The relationship gets weaker at 10-day and 5-day windows. The lead-lag (forward-return) quintile averages are only plotted in the notebook, not printed.

**Trading rules**

| Rule | Total return (as a fraction) | Winning / losing trades | Win rate | Information ratio |
|---|---|---|---|---|
| Long when yesterday's zvol20 is in the top quintile | 2.47 | 45 / 22 | 67.16% | 0.29 |
| Short when yesterday's zvol20 >= 1.5 | -0.63 | 17 / 32 | 34.69% | not computed |

Exploratory variants (also in the notebook):
- 20-day holds without overlap, entering when yesterday's quintile is at or below a cut-off. Total returns were 1.68, 4.75, 11.96, 11.99 and 21.32 for cut-offs 1 to 5. The last one is close to always being invested.
- One-day holds with the same cut-offs: 0.54, 2.14, 7.60, 11.14 and 20.22.
- 5% of capital per signal (quintiles 1 to 3), held 20 days: 6,018 trades, 59.14% win rate, final capital 5.65x.

Two caveats, both visible in the notebook:
- Quintile boundaries are computed on the full sample, so the rules use information that was not available at the time. The notebook notes rolling quintiles as a follow-up.
- Cells that compound the 20-day forward return of every signal day count overlapping periods many times. Their very large totals are not achievable returns.

## How to run

Requirements: Python 3 with `pandas`, `numpy` and `matplotlib`.

```
pip install pandas numpy matplotlib jupyter
jupyter notebook SNP500-Volatility-Vs-Returns.ipynb
```

The notebook reads `assignment_VOL_data.csv`, which is not in the repository, and the saved output of that first cell is a `FileNotFoundError`. The same data is committed as `assignment_VOL_data.xlsx`, sheet `sp`, with columns `Date` and `Close` plus the precomputed indicator columns. Export that sheet to `assignment_VOL_data.csv`, or change the first cell to:

```python
df = pd.read_excel("assignment_VOL_data.xlsx", sheet_name="sp", index_col="Date")  # needs openpyxl
```

The notebook cells were run out of order (execution counts jump between cells), so run it top to bottom to get consistent outputs.

## Files

| File | Contents |
|---|---|
| `SNP500-Volatility-Vs-Returns.ipynb` | Indicators, z-scores, quintile analysis, trading rules |
| `assignment_VOL_data.xlsx` | Input: S&P 500 daily closes, 1960-2000 |
| `Assignment_VOL_data_solution.xlsx` | Excel version: cleaned data, one sheet per volatility quintile, and the quintile-average charts |
| `Report_2.docx` | Short written report on the concurrent and lead-lag relationships and a proposed strategy |
