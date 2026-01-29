# Sales Forecasting Using Machine Learning & Deep Learning
🔍 Project Overview

Accurate sales forecasting is critical for demand planning, inventory optimization, and strategic business decision-making.
This project presents an end-to-end time series forecasting pipeline that combines:

Statistical Models

Machine Learning

Deep Learning

to predict daily retail sales and convert forecasts into actionable business insights.

The workflow follows an industry-style data science lifecycle:

EDA → Statistical Modeling → Machine Learning → Deep Learning → Evaluation → Business Insights

# Dataset

Source: Kaggle – Store Sales Time Series Forecasting

# Key Information

Target Variable: sales

Time Span: Multiple years of daily data

Granularity: Store × Product Family × Date

Additional Signals

Holidays & events

Oil prices

Transaction volumes

Store metadata (type, cluster, location)

# Project Structure

SALES-FORECASTING-TIME-SERIES/

├── data/

│   ├── train.csv

│   ├── test.csv

│   ├── stores.csv

│   ├── oil.csv

│   ├── holidays_events.csv

│   ├── transactions.csv

│   └── sample_submission.csv

├── Time_Series_EDA.ipynb

├── Statistical_Models.ipynb

├── ML_Time_Series_Models.ipynb

├── Multivariate_Feature_Engineering.ipynb

├── DL_LSTM_Forecasting.ipynb

├── Business_Insights_and_Forecasting.ipynb

├── models/

├── gru_sales_forecast_model.h5

└── README.md

# Step 1: Exploratory Data Analysis (EDA)

Converted date column to datetime and sorted chronologically

Aggregated daily total sales

Visualized:

Raw sales trends

Log-transformed sales

Rolling mean & rolling volatility

Performed ADF (Augmented Dickey-Fuller) test for stationarity

Applied differencing to stabilize the series

📌 Result

The sales series is non-stationary with strong trends and volatility — a realistic retail pattern that requires advanced forecasting techniques.

# Step 2: Statistical Time Series Models
Models Implemented

ARIMA

SARIMA

Evaluation Metrics

MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error) 

| Model  | MAE   | RMSE  |
| ------ | ----- | ----- |
| ARIMA  | ~141k | ~176k |
| SARIMA | ~152k | ~205k |


Insight

Aggregated sales reduce seasonal visibility, limiting the effectiveness of purely statistical seasonal models.

# Step 3: Machine Learning Forecasting (XGBoost)

The time series was reframed as a supervised learning problem.

Feature Engineering

Lag features: sales_lag_7, sales_lag_14, sales_lag_30

Rolling statistics (mean & standard deviation)

Transaction volume

Holiday indicators

Oil price percentage change

Store metadata

Model

XGBoost Regressor

Time-based train/test split to prevent data leakage

ML Performance

MAE ≈ 860

RMSE ≈ 1,200

📌 Insight

Machine learning significantly outperformed classical models by capturing non-linear demand patterns.

# Step 4: Deep Learning Forecasting (LSTM & GRU)

Deep learning models were implemented to capture long-term temporal dependencies.

Models

LSTM (Long Short-Term Memory)

GRU (Gated Recurrent Unit)

Results Summary

| Model      | Performance        |
| ---------- | ------------------ |
| LSTM Base  | Moderate           |
| LSTM Tuned | Slight improvement |
| GRU        | **Best overall**   |


📌 Final Model Selection

The GRU model was selected due to:

Lower error metrics

Faster training time

Better generalization

More stable forecasts

📈 Forecast Analysis

Models successfully track overall demand trends

Sharp demand spikes (promotions/holidays) remain challenging

No systematic bias observed

This indicates a stable and reliable forecasting system suitable for business planning.

# Feature Importance & Business Insights
Top Predictors

sales_lag_7

sales_lag_14

sales_lag_30

rolling_std_7

transactions

Interpretation:
Recent demand momentum and short-term volatility are the strongest drivers of future sales.

Low-Impact Features

Store state, type, cluster

Promotion flag

Oil price change

Interpretation:
At an aggregated level, short-term demand patterns dominate macroeconomic and store-level factors.

# Key Learnings

ML and DL outperform classical time-series models for complex retail data

Lag and rolling features are critical

Time-aware validation prevents data leakage

Business interpretation is as important as predictive accuracy

GRU is highly effective for short-term demand forecasting

# Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Statsmodels

Scikit-learn

XGBoost

TensorFlow / Keras

# Future Enhancements

Multivariate deep learning models

Store-level and product-level forecasting

Real-time deployment (Streamlit / FastAPI)

Attention-based architectures (Transformers)

# Data Availability

The raw dataset is not included due to GitHub file size limits.

Download from Kaggle:
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

# Author

Aqsa Abbasi
Machine Learning • Time Series Forecasting • Deep Learning

