# 🚌 Bus Ticket Demand Forecasting System (RedBus Hackathon)

> Machine learning system to forecast **final seat bookings for intercity bus routes 15 days before journey departure**, enabling early demand estimation and operational planning.

---

## 🎯 Problem Statement

The objective of this project is to build a predictive model that estimates the **total number of seats expected to be booked** for a given **bus route and journey date**, using booking and search data available **15 days prior to travel**.

Accurate early demand prediction helps transportation platforms optimize:

- Fleet allocation  
- Dynamic pricing strategies  
- Route planning  
- Supply-demand balancing  

### 📌 Provided Data

- **Seats Booked** — Final confirmed bookings *(Target Variable)*
- **Date of Journey (DOJ)** — Travel date
- **Date of Issue (DOI)** — Booking/Search date
- **Search Count** — User search activity indicating demand intent
- **Route Information** — Source and destination identifiers

**Example:**  
Predict demand for `30-Jan-2025` using only information available on `15-Jan-2025`.

---

## 🛠️ Approach

- Processed and modeled **2.3M+ historical booking records**.
- Encoded route identifiers (`srcid`, `destid`) for model compatibility.
- Constructed **time-aware datasets** aligned with real-world forecasting conditions.
- Performed extensive feature engineering capturing booking and search behavior.
- Applied **Optuna-based hyperparameter optimization**.
- Modeled **route-level demand variations** for improved prediction accuracy.

---

## ✨ Feature Engineering Highlights

- Advance booking gap (`DOJ − DOI`)
- Day-of-week demand patterns
- Monthly seasonality trends
- Holiday and regional travel effects
- Historical route demand behavior
- Search trends as leading demand indicators
- Temporal booking progression signals

---

## 🔍 Model

- **Model Type:** XGBoost Regressor  
- **Hyperparameter Optimization:** Optuna  
- **Validation Strategy:** Time-based holdout split  
- **Evaluation Metric:** RMSE  

✅ **Validation RMSE Achieved:** **192**

The time-aware validation setup prevents future data leakage and simulates real deployment scenarios.

---

## 📈 Key Insights

- Search volume strongly correlates with final seat bookings.
- Demand evolution differs significantly across routes.
- Temporal features significantly improved forecasting performance.
- Leakage-safe validation is essential for real-world time-series prediction.

---

## 🧰 Tech Stack

### Programming
- Python

### Data Processing
- Pandas  
- NumPy  

### Machine Learning
- XGBoost  
- Scikit-learn  

### Optimization
- Optuna  

### Time-Series Analysis
- Statsmodels  

### Visualization
- Matplotlib  
- Seaborn  

---

## 🚀 Outcome

Developed a scalable machine learning pipeline capable of predicting intercity bus seat demand **15 days in advance**, supporting proactive operational and pricing decisions.

---


## 🔮 Future Improvements

- Global multi-route forecasting model
- Deep learning–based temporal models (LSTM / TFT)
- Real-time demand updating pipeline
- Probabilistic demand forecasting
- Integration with dynamic pricing systems
