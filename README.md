# Gold Price Prediction

An experimental Python project that downloads daily SPDR Gold Shares (GLD) market data, trains and evaluates time-series models, and serves an interactive price-prediction dashboard.

> **Disclaimer:** This project is for educational purposes only. Its predictions are experimental, may be inaccurate, and are not financial or investment advice.

## What it does

- Retrieves daily GLD price history from Yahoo Finance, starting in 2015.
- Builds technical-indicator features, including moving averages, RSI, MACD, volatility, and lagged prices and returns.
- Trains an LSTM model with attention using five time-ordered validation folds.
- Compares the model with a plain LSTM, linear regression, random forest, support vector regression, and a naive baseline.
- Saves evaluation results and model artifacts, then starts a Flask web app with a historical-price chart and a short-term forecast control.

The web app forecasts up to 30 trading days. Market data is fetched online, so an internet connection is required.

## Requirements

- Python 3
- The Python packages listed below

From the project directory, create and activate a virtual environment, then install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install numpy pandas torch yfinance joblib scikit-learn matplotlib flask
```

If PowerShell prevents environment activation, you can install packages and run the project with the environment's Python executable directly:

```powershell
.\.venv\Scripts\python.exe -m pip install numpy pandas torch yfinance joblib scikit-learn matplotlib flask
```

## Run

Run the following command from the project directory:

```powershell
python gold_pipeline_simple.py
```

If model artifacts are already present in `models/`, the script skips training and loads them. Otherwise, it trains the models first. When the Flask server starts, open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

If you did not activate the virtual environment, run it directly:

```powershell
.\.venv\Scripts\python.exe gold_pipeline_simple.py
```

To select another Yahoo Finance ticker for the web app, set the `TICKER` environment variable before launching. The default is `GLD`.

```powershell
$env:TICKER = "GC=F"
python gold_pipeline_simple.py
```

## Project files

```text
gold_pipeline_simple.py   Data processing, model training, evaluation, and Flask app
models/                   Trained model checkpoints, scalers, and bias-correction value
results/                  Evaluation charts and predictions CSV
```

When training runs, it creates or updates these files:

- `models/cv_fold_1.pt` through `models/cv_fold_5.pt` — trained fold model checkpoints
- `models/feature_scaler.pkl` and `models/target_scaler.pkl` — preprocessing scalers
- `models/bias_correction.txt` — prediction bias correction
- `results/predictions.csv` — actual and predicted prices
- `results/predictions_vs_actual.png`, `results/error_distribution.png`, and `results/model_comparison.png` — evaluation charts

## Web prediction endpoint

The dashboard submits forecasts to `POST /predict`. You can also send a JSON request directly:

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:5000/predict `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"days": 7}'
```

The request's `days` value selects the requested forecast length; forecasts are capped at 30 trading days.
