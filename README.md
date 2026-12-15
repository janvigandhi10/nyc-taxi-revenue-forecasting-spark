# NYC Taxi Revenue Forecasting with Spark: Taxi + Weather + Events

![PySpark](https://img.shields.io/badge/PySpark-MLlib-E25A1C?logo=apachespark&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-Dataproc_%2B_GCS-4285F4?logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-S3-FF9900?logo=amazonwebservices&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Big Data](https://img.shields.io/badge/data-80M%2B_taxi_trips-2E7D32)

A big-data pipeline built on **Apache Spark** that joins three years (2022–2024) of
**NYC yellow taxi trips** with **NOAA weather** and **NYC permitted-event** data to:

1. **Forecast taxi revenue** every 30 minutes, including a recursive forecast for all of 2025
2. **Predict demand surges** caused by events near a pickup zone

> UChicago MS in Applied Data Science · Big Data & Cloud Computing final project · Group 1

![2024 monthly revenue: actual vs. predicted](figures/monthly_actual_vs_predicted_2024.png)

## Highlights

- **Scale:** cleaned ~81M raw taxi trips down to **43.8M valid trips** with distributed
  PySpark rules (fare reconciliation, speed and distance limits, fare-range checks),
  then joined weather and event data to them
- **Revenue forecast (GBT):** on held-out 2024 data, monthly **R² ≈ 0.97–0.98** and
  predicted monthly revenue **within 2% of actual** every month
- **Fixed overfitting:** removed same-interval taxi features that leaked the answer and
  added **rolling time-series cross-validation**, cutting the validation/train RMSE gap
  from **2.5× to 1.3×**
- **Surge detection:** an MLP classifier reached **ROC-AUC 0.96 / PR-AUC 0.86** on an
  imbalanced surge label (about 7% positives)

## Architecture

```mermaid
flowchart LR
    A[NYC TLC yellow taxi<br/>Parquet, 2022-2024] --> S3[(AWS S3<br/>raw landing)]
    B[NOAA CDO API<br/>daily weather] --> S3
    C[NYC Open Data<br/>permitted events] --> GCS
    S3 -.-> GCS[(GCS bucket<br/>parquet / curated)]
    GCS --> CLEAN[PySpark on Dataproc<br/>cleaning + join]
    CLEAN --> EDA[EDA]
    CLEAN --> FE[Feature engineering<br/>30-min buckets, lags,<br/>moving averages, cyclical time]
    FE --> REV[Revenue forecasting<br/>GBT + Random Forest]
    FE --> SURGE[Surge prediction<br/>GBT + MLP classifiers]
    REV --> OUT[(2025 forecast<br/>saved pipelines)]
    SURGE --> OUT
```

## My role: Janvi Gandhi

- **Data ingestion to AWS S3** ([`01_data_ingestion/upload_raw_data_to_s3.ipynb`](notebooks/01_data_ingestion/upload_raw_data_to_s3.ipynb)):
  pulled NOAA weather through its API and streamed three years of monthly taxi
  Parquet files into an S3 bucket with boto3
- **Gradient-Boosted Tree revenue model**, end to end ([`04_revenue_forecasting/gbt_revenue_forecast.ipynb`](notebooks/04_revenue_forecasting/gbt_revenue_forecast.ipynb)):
  - aggregated trips, weather, and events into 30-minute buckets and backfilled
    missing intervals
  - engineered lag, moving-average, and sine/cosine hour and day-of-week features
  - diagnosed overfitting caused by leaking features, then rebuilt the model with
    leak-free features and 3-fold rolling time-series CV for tuning
  - saved the final Spark ML pipeline and produced a **recursive half-hourly
    revenue forecast for all of 2025** (17,520 intervals)

Teammates built the weather extraction, shared cleaning and EDA, the Random Forest
borough-level model, and the surge classifiers. All notebooks are included so the
full pipeline can be followed.

![January 2024 actual and predicted vs. January 2025 forecast](figures/jan2024_vs_jan2025_forecast.png)

## Repository layout

```
notebooks/
  01_data_ingestion/      upload_raw_data_to_s3, weather_data_extraction
  02_data_cleaning/       data_cleaning_and_join (taxi rules, weather + events join)
  03_eda/                 taxi, weather, events, combined EDA
  04_revenue_forecasting/ gbt_revenue_forecast (main), random_forest_revenue_forecast
  05_surge_prediction/    feature engineering, data prep, GBT + MLP classifiers
figures/                  exported result plots
```

## Results in detail

**GBT revenue model, validated on 2024 (trained on 2022–2023)**

| | Initial model | Final model |
|---|---|---|
| Features | includes same-interval taxi aggregates | leak-free: lags, moving averages, time, weather, events |
| Tuning | single split, hand-picked params | 3-fold rolling time-series CV |
| Val / train RMSE ratio | 2.54× | **1.32×** |
| Best params | | maxDepth 3, maxIter 100, stepSize 0.05 |

Monthly 2024 metrics for the final model: R² 0.973–0.982, MAPE 12–14%, and monthly
revenue totals within ±2% of actual.

**Surge classifiers** (validation): GBT with class weights reached ROC-AUC 0.956 and
recall 0.91. The MLP reached ROC-AUC 0.961, PR-AUC 0.856, and F1 0.74.

## Data sources

| Dataset | Source | Coverage |
|---|---|---|
| Yellow taxi trips | [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 2022–2024, monthly Parquet |
| Weather | [NOAA Climate Data Online](https://www.ncdc.noaa.gov/cdo-web/) (GHCND) | Central Park, JFK, LaGuardia, and other stations |
| Events | [NYC Permitted Event Information](https://data.cityofnewyork.us/City-Government/NYC-Permitted-Event-Information/tvpp-9vvx) | 2022–2024 |

Raw data is not committed because the taxi files alone are about 2 GB. The notebooks
read from cloud storage (`s3://` for ingestion, `gs://` for processing on Dataproc).

## How to run

1. Create a Spark environment (the project ran on a **GCP Dataproc** cluster with
   Jupyter) and `pip install -r requirements.txt`.
2. Copy `.env.example` to `.env` and fill in your own AWS, NOAA, and Google
   credentials. Nothing is hardcoded.
3. Point the bucket paths in the notebooks at your own S3/GCS buckets, then run
   the notebook folders in order, 01 → 05.
