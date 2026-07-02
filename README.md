# Retail Sales Forecasting (Rossmann)

Forecasting daily store sales on the Rossmann data with four models: Seasonal Naive, Ridge, LightGBM and TFT.

## Notebooks (run in this order)

1. notebooks/eda.ipynb
2. notebooks/modeling.ipynb
3. notebooks/results.ipynb

modeling.ipynb uses src/tft_forecast.py for the TFT model.

## Folders

- data/ raw and processed data (not tracked)
- src/ python code
- models/ saved models (not tracked)
- reports/figures/ figures
- results/ metrics and tables

## Setup

Python 3.11.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Data

Not included. Get train.csv and store.csv from the Kaggle Rossmann Store Sales competition and put them in data/raw/.
