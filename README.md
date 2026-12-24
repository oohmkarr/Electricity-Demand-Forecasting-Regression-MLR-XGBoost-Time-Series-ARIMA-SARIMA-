# ⚡ Electricity Consumption Forecasting (1-Day, 1-Week & 1-Month Horizons)

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-MLR-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Regressor-green)
![Statsmodels](https://img.shields.io/badge/Statsmodels-ARIMA%20%7C%20SARIMA-blueviolet)

An end-to-end electricity consumption forecasting project comparing **weather-driven regression models** (**MLR**, **XGBoost**) against **classical time-series models** (**ARIMA**, **SARIMA**) across **1-day**, **1-week**, and **1-month** forecasting horizons.

> **Target Variable Note:** The target is the **average electricity consumption across the three zones** rather than their combined total load.

---

## 📌 Project Overview

Accurate power demand forecasting helps utilities balance supply, reduce wastage, and plan maintenance. This project investigates how model performance shifts when moving from **short-term (1-day)** to **medium-term (1-week and 1-month)** horizons, comparing feature-based regression with autocorrelation- and seasonality-based time-series models.

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[Raw Data] --> B[Cleaning & Preprocessing]
    B --> C[Target: Avg of 3 Zones]
    C --> D[EDA & Seasonality Analysis]
    D --> E[Time-Aware Train/Test Split]
    E --> F[Regression: MLR, XGBoost]
    E --> G[Time Series: ARIMA, SARIMA]
    F --> H[Evaluation: 1-Day, 1-Week, 1-Month]
    Key Takeaways
A time-aware split prevents future information from leaking into training.

Regression models (MLR, XGBoost) leverage external weather and calendar context, whereas ARIMA/SARIMA rely purely on historical patterns and seasonality.

Evaluating across 1-day, 1-week, and 1-month windows highlights the trade-off between short-term precision and medium-term stability.
