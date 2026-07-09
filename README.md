# 🚗 Indonesia Vehicle Sales Forecasting using Time Series

A machine learning project developed for **PEDAS** to forecast monthly vehicle sales of major automotive brands in Indonesia using historical sales data from **GAIKINDO (Gabungan Industri Kendaraan Bermotor Indonesia)**.

## 📌 Project Overview

This project aims to build an end-to-end time series forecasting pipeline by comparing multiple forecasting models and combining them through an ensemble approach to generate robust vehicle sales predictions.

The forecasting covers five leading automotive brands in Indonesia:

- Toyota
- Daihatsu
- Mitsubishi
- Honda
- Suzuki

---

## 🎯 Objectives

- Analyze historical vehicle sales trends.
- Compare multiple time-series forecasting models.
- Evaluate forecasting performance using standard regression metrics.
- Generate monthly sales predictions for each automotive brand.
- Improve prediction stability using an ensemble forecasting approach.

---

## 📊 Dataset

Source:
- **GAIKINDO (Gabungan Industri Kendaraan Bermotor Indonesia)**

Data consists of monthly vehicle sales for five automotive brands in Indonesia.

| Brand | Predicted Sales |
|--------|----------------:|
| Toyota | 11,606 |
| Mitsubishi | 7,227 |
| Daihatsu | 6,308 |
| Honda | 3,745 |
| Suzuki | 2,915 |

---

## ⚙️ Methodology

The project follows an end-to-end machine learning workflow:

1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Time Series Forecasting
6. Model Evaluation
7. Ensemble Forecasting
8. Final Prediction

---

## 🤖 Forecasting Models

The following forecasting methods were implemented and compared:

- SARIMA
- Holt-Winters Exponential Smoothing
- Prophet
- Simple Moving Average (SMA)

A **Weighted Ensemble** was then applied using model performance to improve prediction robustness.

---

## 📈 Evaluation Metrics

Model performance was evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- SMAPE (Symmetric Mean Absolute Percentage Error)

### Competition Result

- **SMAPE:** **38.76%**
- Competition: **PEDAS 2025 – Pesta Data Nasional**

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Prophet
- Matplotlib
- Jupyter Notebook

---

---

## 📷 Sample Prediction

| Brand | Forecast |
|--------|---------:|
| Toyota | 11,606 |
| Mitsubishi | 7,227 |
| Daihatsu | 6,308 |
| Honda | 3,745 |
| Suzuki | 2,915 |

<img width="1189" height="690" alt="image" src="https://github.com/user-attachments/assets/09366f12-ad02-455d-a69e-7d4fe93d0203" />

---
