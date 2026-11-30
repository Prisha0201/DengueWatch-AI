# DengueWatch AI

Explainable Dengue Forecasting & Early-Warning Intelligence platform built with a React + TypeScript (Vite, MUI, Recharts, React-Leaflet) frontend and a FastAPI + Python ML backend, using the DrivenData DengAI dataset (San Juan and Iquitos).

## Features

- **Data & Feature Pipeline:** Automated validation, cleaning, and leakage-safe lag and rolling climate/case features.
- **Multi-Horizon Modeling:** Per-city, per-horizon (`1`, `2`, `4`, `8` weeks) models including Seasonal Naive, 4-Week Mean, Negative Binomial, SARIMAX, Random Forest, and XGBoost.
- **Walk-Forward Validation:** Expanding-window cross-validation with horizon gaps plus a final holdout evaluation.
- **Evaluation & Early Warning:** MAE, RMSE, R², MASE, outbreak precision/recall/F1, false-alarm/missed weeks, outbreak warning lead time, and residual-based prediction intervals.
- **Explainability & Risk Prioritization:** SHAP feature attributions (with built-in importance fallback), percentile-based risk categories, and area ranking with optional population-normalized incidence.
- **Interactive Dashboard & Reporting:** FastAPI REST service, React dashboard with interactive city-level map, automated EDA/evaluation plots, exploratory notebook, and optional MLflow experiment tracking.

## Forecasting Assumptions

A forecast issued at origin week *t* for horizon *h* predicts cases in week *t + h* using only climate and case observations available up to *t*. No future weather data is used. Targets are shifted per city, and imputation, feature selection, and risk thresholds are fit strictly on training data.

## Setup

### 1. Dataset

Download `dengue_features_train.csv` and `dengue_labels_train.csv` from the [DrivenData DengAI competition](https://www.drivendata.org/competitions/44/dengai-predicting-disease-spread/data/) and place both files in `backend/data/raw/`.

### 2. Backend (Python 3.11 or 3.12)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

python -m pytest
python -m scripts.train_models
python -m scripts.generate_reports
python -m scripts.run_forecast
uvicorn api.main:app --port 8000
```

- On Linux/macOS, activate the virtual environment with `source .venv/bin/activate`.
- API documentation is available at `http://localhost:8000/docs`.
- To inspect logged experiments in MLflow: `mlflow ui --backend-store-uri artifacts/mlruns`.

### 3. Frontend

```powershell
cd frontend
npm install
npm run dev
```

- Dashboard runs at `http://localhost:5173`.
- Verification commands: `npm run lint`, `npm test`, `npm run build`.

### 4. Exploratory Notebook

Run `notebooks/01_exploratory_analysis.ipynb` from the `notebooks/` directory.

## Configuration & Metric Notes

- **Population-Normalized Ranking:** DengAI does not include population figures. To enable incidence per 100,000, set official population values for both `sj` and `iq` under `population` in `backend/configs/config.yaml` and cite the source in `population_source`. Without these values, ranking defaults to raw case counts.
- **Outbreak Warning Lead Time:** An outbreak episode is a contiguous run of weeks at or above the training-derived outbreak threshold. An episode counts as warned only if flagged by a forecast within 4 weeks prior to or during the episode that was issued at or before the episode's start week; lead time is the number of weeks between forecast issue and episode start.
- **SARIMAX:** Uses ARMA(2,1) on log-transformed cases with annual Fourier terms and supports operational forecasts from the latest origin only.
- **Prediction Intervals:** Constructed from walk-forward residual quantiles.

## Project Structure

- `backend/src/` — Data loading, feature engineering, modeling, evaluation, forecasting, risk classification, prioritization, explainability, tracking, and plotting
- `backend/api/main.py` — FastAPI service
- `backend/scripts/` — CLI entrypoints for training, report generation, and forecasting
- `backend/tests/` — Unit and leakage-prevention tests
- `frontend/src/` — React pages, visualization components, hooks, theme, and API client
- `notebooks/` — Exploratory data analysis notebook

## Troubleshooting

- **`503 Model artifact missing`:** Run `python -m scripts.train_models` before starting the API.
- **`Dataset files not found`:** Ensure both DengAI CSV files are placed in `backend/data/raw/`.
- **Frontend cannot reach backend:** Confirm `uvicorn` is running on port `8000`, or set `VITE_API_URL` in `frontend/.env`.
- **CORS errors:** Configure `FRONTEND_ORIGIN` for the backend environment.
- **Unavailable models:** Ensure optional dependencies (`xgboost`, `statsmodels`, `shap`, `mlflow`) are installed.
- **Blank map tiles:** Verify internet connectivity for loading OpenStreetMap tiles.

## Limitations & Ethics

This is a retrospective research prototype covering two cities (San Juan and Iquitos). Feature correlations and attributions do not establish causation, and percentile risk bands are statistical indicators rather than clinical thresholds. Do not use this prototype for operational public-health decisions. Respect DrivenData's dataset terms and do not commit raw data files.
