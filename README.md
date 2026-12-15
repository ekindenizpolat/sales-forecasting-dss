# Sales Forecasting and Inventory Decision Support System

A machine learning–based decision support system for a multi-store retail chain. It forecasts daily sales with **XGBoost**, compares the results with classical time series models, and turns the forecasts into inventory decisions: **safety stock, reorder point and a recommended stock level for each store**. Results are served through a **Flask** API and an interactive, role-based web dashboard.

Graduation project in Computer Engineering at Haliç University (2026). Presented orally and published in the proceedings of the **X International Antalya Scientific Research and Innovative Studies Congress** (May 2026, pp. 979–987).

## Highlights

- **XGBoost forecasting model:** 90.65% accuracy (MAPE 9.35%) as published; see [Known Limitations](#known-limitations)
- **Time series baselines:** Holt-Winters and SARIMA (weekly seasonality)
- **Inventory decisions:** safety stock, reorder point (ROP) and recommended stock level for every store, at a 95% service level
- **Business analytics:** promotion lift, store type comparison, school holiday impact, competition distance, weekday patterns and store rankings
- **Role-based dashboard:** an Admin uploads data, runs the analysis and sees chain-wide results; Viewers see the forecasts and insights for their own store

## Dataset

[Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales) (Kaggle): daily sales for 1,115 Rossmann drug stores in Germany (2013–2015), with store, promotion, holiday and competition information.

The data is not included in this repository. Download `train.csv` and `store.csv` from Kaggle and place them in the project folder.

## How It Works

1. **Data preparation:** sales data is merged with store information. Rows with missing store attributes are removed, which leaves 365 stores with complete information.
2. **Feature engineering:** calendar features (year, month, day, weekday), promotion flag, lag features (1 and 7 days) and rolling averages (3 and 7 days).
3. **Forecasting:** an XGBoost regressor is trained on the first 80% of the time series and tested on the last 20% (chronological split, no shuffling).
4. **Time series models:** Holt-Winters and SARIMA(1,1,1)(1,1,1,7) forecast total chain sales 200 days ahead.
5. **Inventory decisions** for each store:
   - Safety Stock = Z × σ(demand) × √(lead time), with Z = 1.65 (95% service level) and a lead time of 7 days
   - Reorder Point = average daily demand × lead time
   - Recommended Stock = Reorder Point + Safety Stock
6. **Dashboard:** `analyse.py` writes all charts and result tables to `graphs/`; the Flask backend serves them to the dashboard.

## Results

| Metric | XGBoost |
| --- | --- |
| MAE | 621.84 |
| RMSE | 1,084.01 |
| MAPE | 9.35% |
| Accuracy (100 − MAPE) | 90.65% |

![Actual vs predicted sales](graphs/xgboost_prediction.png)

![Actual vs predicted scatter](graphs/actual_vs_predicted_scatter.png)

### Time series forecasts

![Holt-Winters forecast](graphs/holt_winters.png)

![SARIMA forecast](graphs/sarima.png)

### Inventory recommendations

![Top 10 stores by recommended stock](graphs/inventory_decision.png)

### Business insights

| Finding | Value |
| --- | --- |
| Average sales lift on promotion days | +87.2% |
| Sales lift during school holidays | +16.5% |
| Best performing store type | Type D |

## Known Limitations

- **Rolling average features include the current day.** `Rolling_Mean_3` and `Rolling_Mean_7` are computed without shifting, so each one contains the sales value being predicted. This leaks part of the target into the inputs and inflates the reported accuracy. Shifting the rolling windows by one day (`shift(1)` before `rolling`) gives about **85.5% accuracy**, and about **87.4%** when the store's `Open` flag is also used as a feature. This is planned as the first fix.
- **Store coverage:** removing rows with any missing store attribute keeps 365 of 1,115 stores. Filling these fields instead of dropping them would let the model use all stores.
- **Historical data only:** the system does not use real-time data or external factors such as weather and economic conditions.
- **Future work:** LSTM models, hyperparameter tuning, SHAP-based explainability and automatic stock alerts.

## Dashboard and API

The dashboard (`index.html`) is a single-page app built with HTML, CSS, JavaScript and Chart.js. The Flask backend (`backend.py`) runs on port 5050.

| Endpoint | Description |
| --- | --- |
| `POST /api/login` | Log in as Admin or Viewer |
| `POST /api/upload` | Upload `train.csv` and `store.csv` (Admin) |
| `POST /api/analyze` | Run the full analysis pipeline (Admin) |
| `GET /api/metrics`, `/api/kpis`, `/api/insights` | Model metrics, KPIs and insights |
| `GET /api/inventory`, `/api/store_ranking` | Inventory recommendations and store ranking |
| `GET /api/store/<id>/summary`, `/forecast`, `/inventory` | Per-store results (Viewer) |

**Demo accounts** (for local testing only): `admin` / `admin123` and `viewer` / `viewer123`. A production version would store users in a database with hashed passwords.

## Getting Started

```bash
git clone https://github.com/ekindenizpolat/sales-forecasting-dss.git
cd sales-forecasting-dss
pip install -r requirements.txt

# Place train.csv and store.csv from Kaggle in this folder, then:
python analyse.py      # trains the models and writes graphs/ (SARIMA can take a few minutes)
python backend.py      # starts the API at http://localhost:5050
```

Open http://localhost:5050 in a browser and log in with a demo account.

## Project Structure

```
├── analyse.py     # data preparation, models, inventory decisions, charts and result tables
├── backend.py     # Flask API with role-based access
├── index.html     # dashboard (HTML, CSS, JavaScript, Chart.js)
└── graphs/        # generated charts (PNG) and result tables (CSV)
```

## System Design

The system was modeled with UML (use-case, class, activity and sequence diagrams) and an ER diagram before implementation.

## Tech Stack

Python · Pandas · NumPy · Scikit-learn · XGBoost · Statsmodels · Matplotlib · Flask · HTML/CSS/JavaScript · Chart.js

## Authors

- **Ekin Deniz Polat**
- **İrem İnç**

Department of Computer Engineering, Haliç University, İstanbul

## Citation

Polat, E. D., & İnç, İ. (2026). Sales Forecasting and Inventory Decision Support System Using Machine Learning. In *Proceedings of the X International Antalya Scientific Research and Innovative Studies Congress* (pp. 979–987). Antalya, Türkiye. ISBN 979-8-89695-451-4.
