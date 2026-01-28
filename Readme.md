# Sales Forecasting Using Machine Learning & Time Series Analysis
# 🔍 Project Overview

Accurate sales forecasting is essential for effective demand planning, inventory optimization, and strategic business decision-making.
This project builds an end-to-end time series forecasting pipeline using both statistical models and machine learning techniques to predict daily retail sales and translate results into actionable business insights.

The workflow mirrors an industry-style data science pipeline:

EDA → Statistical Modeling → ML Forecasting → Evaluation → Business Insights

# 📊 Dataset

Source: Kaggle – Store Sales Time Series Forecasting

# Key Information

Target Variable: sales

Time Span: Multiple years of daily data

Granularity: Store × Product Family × Date

Additional Signals:

Holidays & events

Oil prices

Transaction volumes

Store metadata (type, cluster, location)

# 🧪 Project Structure

SALES-FORECASTING-TIME-SERIES/

├── data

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

├── Business_Insights_and_Forecastig.ipynb

├── Multivariate_Feature_Engineering.ipynb

└── README.md


# Step 1: Exploratory Data Analysis (EDA)

Converted date column to datetime and sorted chronologically

Aggregated daily total sales

Visualized:

Raw sales trends

Log-transformed sales

Rolling mean and rolling volatility

Performed ADF (Augmented Dickey-Fuller) test for stationarity

Applied differencing to stabilize the series

📌 Result

The sales series is non-stationary, exhibiting strong trends and volatility — a common real-world retail pattern requiring specialized forecasting techniques.

# 📉 Step 2: Statistical Time Series Models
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



📌 Insight

When sales are aggregated across stores and products, clear seasonal patterns weaken, limiting the effectiveness of seasonal statistical models.

# Step 3: Machine Learning Forecasting (XGBoost)

To capture non-linear demand patterns, the time series problem was reframed as a supervised learning task.

Feature Engineering

Lag features: sales_lag_7, sales_lag_14, sales_lag_30

Rolling statistics: rolling mean & rolling standard deviation

Transactions volume

Holiday indicators

Oil price percentage change

Store metadata

Model

XGBoost Regressor

Time-based train–test split to prevent data leakage

# ML Performance

MAE ≈ 860

RMSE ≈ 1,200

📌 Machine learning models significantly outperformed statistical baselines, demonstrating superior ability to model complex, non-linear demand behavior.

# Feature Importance & Business Insights
🥇 Top Predictors

sales_lag_7

sales_lag_14

sales_lag_30

rolling_std_7

transactions

Interpretation:
Recent sales momentum and short-term volatility are the strongest drivers of future demand.

🔻 Low-Impact Features

Store state, type, cluster

onpromotion

oil_price_change

Interpretation:
At an aggregated level, short-term demand behavior dominates macroeconomic and store-level factors.

# Forecast Analysis

Model accurately tracks overall demand trends

Misses some sharp retail spikes (expected in real-world data)

No consistent over- or under-prediction observed

📌 Indicates a stable and reliable forecasting system suitable for business planning.

# Key Learnings

Machine learning significantly outperforms classical time series models for complex retail demand

Lagged sales and rolling statistics are critical forecasting features

Time-aware validation is essential to avoid data leakage

Business interpretation is as important as predictive accuracy

# Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Statsmodels

Scikit-learn

XGBoost

# Future Enhancements

Implement deep learning models (LSTM / GRU)

Compare ML vs deep learning forecasting performance

Extend forecasts to store- or product-level granularity


# Data Folder

Raw dataset is not included due to GitHub file size limits.

Download dataset from:
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data


# 👩‍💻 Author

Aqsa Abbasi
Machine Learning | Time Series Forecasting 