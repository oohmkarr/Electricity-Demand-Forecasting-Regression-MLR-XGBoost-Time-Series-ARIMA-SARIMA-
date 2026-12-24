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
    A["Raw Data"] --> B["Cleaning & Preprocessing"]
    B --> C["Target: Avg of 3 Zones"]
    C --> D["EDA & Seasonality Analysis"]
    D --> E["Time-Aware Train/Test Split"]
    E --> F["Regression: MLR, XGBoost"]
    E --> G["Time Series: ARIMA, SARIMA"]
    F --> H["Evaluation: 1-Day, 1-Week, 1-Month"]
    G --> H
```

### 🔑 Key Takeaways

* **Time-Aware Splitting Eliminates Data Leakage:** Using a chronological train-test split ensures the models are strictly evaluated on unseen future data, preventing temporal leakage and producing realistic estimates of real-world forecasting performance.
* **Target Definition Matters for Multi-Zone Consistency:** Forecasting the **average electricity consumption across the three zones** rather than their combined total load normalises the scale, reduces distortion from individual zone spikes, and keeps cross-horizon comparisons clean and interpretable.
* **Exogenous Features vs. Historical Autocorrelation:** Comparing regression models (**MLR, XGBoost**) against classical time-series models (**ARIMA, SARIMA**) highlights a fundamental trade-off—weather- and calendar-driven models capture external demand drivers, while time-series models rely solely on past consumption patterns and repeating seasonality.
* **Linear Baseline vs. Non-Linear Flexibility:** **Multiple Linear Regression (MLR)** establishes a fast, interpretable benchmark for linear relationships, whereas **XGBoost** captures complex non-linear interactions between weather variables and calendar effects that often drive sudden short-term demand shifts.
* **Seasonality Becomes Critical as Horizons Expand:** Moving from **1-day (short-term)** to **1-week** and **1-month (medium-term)** windows increases forecast uncertainty. While feature-rich models excel when short-term weather inputs are reliable, **SARIMA** explicitly accounts for repeating daily and weekly cycles, offering stronger structural stability over longer horizons.
* **Multi-Metric Evaluation Gives the Full Picture:** Tracking **RMSE** (sensitive to large peak errors), **MAE** (easy-to-interpret average error in consumption units), and **MAPE (%)** (scale-free percentage error) ensures model selection accounts for both peak-load reliability and overall consistency across horizons.
