# Market data analysis

One notebook, `market_data_analysis.ipynb`:

1. PCA of daily Treasury yield changes (3m, 2y, 10y, 30y)
2. Regressions on overlapping returns: a simulation, then SPY's next 21-day return on log VIX
3. Lower-tail dependence of SPY with EEM, HYG and TLT, before and after scaling by an EMA volatility
4. Seasonal differences and SARIMAX forecasts of US electric and gas utility output

## Data

Not included. Set `MARKET_DATA_DIR` to a folder with one parquet file per series at `<group>/daily/<SYMBOL>.parquet`.
Market files have columns `date, open, high, low, close, volume`; FRED and NOAA files have `date` and one column named after the series.

Series used: SPY, VIX, EEM, HYG, TLT (IBKR); DGS3MO, DGS2, DGS10, DGS30, IPG2211A2N (FRED); NOAA_HDD, NOAA_CDD (NOAA).

## Run

```bash
pip install -r requirements.txt
export MARKET_DATA_DIR=/path/to/data
jupyter lab market_data_analysis.ipynb
```

Figures are saved to `figures/` (or `FIG_DIR`). They use the Source Sans 3 font if it is installed (free on Google Fonts); otherwise matplotlib falls back to DejaVu Sans.
