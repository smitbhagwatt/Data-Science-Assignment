# Weather Trend Forecasting & Analysis

> Data Science Project — PM Accelerator Internship Assessment A

**Built by:** Smit | MIT-WPU ECE-AIML, Batch 2023–27

---

## Overview

An advanced-tier data science analysis on the **Global Weather Repository** dataset from Kaggle.
This project covers data cleaning, exploratory data analysis, anomaly detection, multi-model weather forecasting,
ensemble learning, SHAP feature importance, and spatial analysis with interactive maps.

## PM Accelerator Mission

The PM Accelerator program is designed to support PM professionals through every stage of their career.
From students looking for entry-level jobs to Directors looking to make a leadership switch,
we help every PM to take the next step in their career.

---

## Dataset

- **Source:** [Kaggle — Global Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)
- **Size:** ~47,000+ rows × 41 columns
- **Features:** Temperature, wind, pressure, precipitation, humidity, cloud cover, UV index, air quality (CO, O₃, NO₂, SO₂, PM2.5, PM10), visibility, astronomical data

## Notebooks

| # | Notebook | Description |
|---|----------|-------------|
| 1 | `01_data_cleaning.ipynb` | Data audit, cleaning, null handling, outlier capping, feature engineering |
| 2 | `02_eda.ipynb` | Exploratory data analysis — 10+ visualizations, correlation heatmap, distribution plots |
| 3 | `03_anomaly_detection.ipynb` | IsolationForest + Z-score anomaly detection, climate trend analysis |
| 4 | `04_forecasting_models.ipynb` | ARIMA, Prophet, XGBoost + Weighted Ensemble with SHAP importance |
| 5 | `05_spatial_climate.ipynb` | Folium choropleth maps, KMeans weather clustering, geographical patterns |

## Key Results

| Model | MAE (°C) | RMSE (°C) | MAPE (%) | Weight |
|-------|----------|-----------|----------|--------|
| ARIMA/SARIMA | 18.60 | 20.38 | 56.45 | 0.084 |
| Facebook Prophet | 4.35 | 5.26 | 13.85 | 0.325 |
| XGBoost | **2.22** | **2.89** | **7.90** | 0.591 |
| **Ensemble** | **3.45** | **4.16** | **10.94** | — |

> 🏆 **Best individual model: XGBoost** with MAE=2.22°C and MAPE=7.90%. The weighted ensemble combines all three models using inverse-RMSE weighting.

## Tech Stack

| Category | Libraries |
|----------|-----------|
| Core | Python 3.10+, pandas, numpy |
| Visualization | matplotlib, seaborn, plotly, folium |
| ML / Forecasting | scikit-learn, statsmodels, xgboost, prophet |
| Anomaly Detection | IsolationForest (sklearn), scipy (Z-score) |
| Feature Importance | SHAP, permutation importance |
| Report | Jupyter Notebook, nbconvert (HTML export) |

## Project Structure

```
data-science/
├── data/
│   ├── raw/
│   │   └── GlobalWeatherRepository.csv
│   └── processed/
│       └── weather_clean.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_anomaly_detection.ipynb
│   ├── 04_forecasting_models.ipynb
│   └── 05_spatial_climate.ipynb
├── report/
│   └── weather_analysis_report.html
├── requirements.txt
└── README.md
```

## How to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Download dataset from Kaggle
# Place GlobalWeatherRepository.csv in data/raw/

# 3. Run notebooks in order
jupyter notebook notebooks/
```

## Deliverables

- [x] GitHub repo (public) with all notebooks and report
- [x] requirements.txt with pinned library versions
- [x] README.md with methodology, results, how to run
- [x] PM Accelerator mission statement in notebooks
- [x] HTML report (exported via nbconvert)
- [ ] 1–2 min demo video

## Assessment Track
- ✅ **Completed Basic + Extra Features / Advanced Models** (Includes Spatial Analysis, Anomaly Detection, and Weighted Ensembles)

---

*Built with ❤️ for PM Accelerator Internship Assessment*
