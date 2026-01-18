# 🚖 Uber Trip Demand Analysis & Forecasting  
**NYC | Jan–Feb 2015 | Data Analytics & Machine Learning Project**

---

## 📌 Project Overview

Ride-hailing platforms like Uber operate in a fast-moving, demand-sensitive ecosystem. Even small mismatches between rider demand and driver supply can lead to lost revenue, surge-pricing backlash, and poor customer experience.

This project analyzes **NYC Uber trip data from January–February 2015** to uncover demand patterns and build a **short-term demand forecasting model** using machine learning.  
The project follows a complete, industry-aligned **data analytics lifecycle**, designed from the perspective of a **Data Analytics Intern**, with strong emphasis on **business relevance, interpretability, and operational impact**.

---

## 🎯 Business Problem

Uber demand fluctuates daily due to:
- Day of the week
- User behavioral patterns (weekdays vs weekends)
- Recent historical demand momentum

Without accurate forecasting:
- Driver supply may fall short during peak periods
- Operational costs increase
- Customer satisfaction declines

**Objective:**  
Identify short-term demand patterns and build a forecasting model to support **driver allocation, surge pricing preparation, and operational planning**.

---

## 📊 Dataset Description

- **Dataset Name:** `Uber-Jan-Feb-FOIL.csv`
- **Source:** NYC Taxi & Limousine Commission (FOIL request)
- **Time Period:** Jan 1, 2015 – Feb 28, 2015
- **Granularity:** Daily aggregated data

### Key Columns

| Column | Description |
|------|------------|
| Date | Observation date |
| Trips | Total Uber trips per day |

This aggregation level is ideal for **trend analysis and short-term forecasting**, rather than individual ride prediction.

---

## 🧹 Data Processing & Quality Checks

Steps performed:
1. Loaded data using **Pandas**
2. Converted `Date` column to datetime format
3. Sorted records chronologically
4. Checked for missing and duplicate values

✅ **Outcome:**  
The dataset was clean, consistent, and required minimal preprocessing.

---

## 🔍 Exploratory Data Analysis (EDA)

### Key Insights
- Strong **weekly seasonality** observed
- **Friday and Saturday** show peak demand
- Weekend demand consistently exceeds weekdays
- No extreme outliers → stable, predictable demand

EDA confirmed the dataset is **highly suitable for regression-based forecasting models**.

---

## 🧠 Feature Engineering

To maintain interpretability and business alignment, the following features were engineered:

### Time-Based Features
- `Day`
- `Month`
- `Weekday`

### Lag & Momentum Features
- `Trips_Lag_1` → Previous day demand
- `Rolling_7` → 7-day moving average

**Rationale:**  
Recent historical demand is often the strongest predictor of near-future behavior. These features capture both **momentum** and **recurring weekly cycles**.

---

## 🤖 Model Building

### Algorithm Used
**Random Forest Regressor**

### Why Random Forest?
- Captures non-linear relationships
- Robust to daily demand noise
- Performs well on structured tabular data
- Requires minimal feature scaling

### Train–Test Strategy
- Time-based split (no shuffling)
- First 80% → Training
- Last 20% → Testing

This approach prevents **data leakage** and mirrors real-world forecasting scenarios.

---

## 📈 Model Evaluation

### Evaluation Metrics
- **MAE (Mean Absolute Error)**
- **MAPE (Mean Absolute Percentage Error)**

### Results
- Low MAE → Predictions close to actual demand
- Stable MAPE → Reliable relative accuracy
- Actual vs Predicted plots show strong trend alignment

The model successfully captures **weekly seasonality and short-term demand variations**.

---

## 💼 Business Insights & Value

### Key Insights
- Weekend demand surge is statistically significant
- Yesterday’s demand strongly influences today’s trips
- Simple, interpretable models can outperform complex approaches

### Business Applications
- **Driver Supply Planning:** Align driver incentives with predicted peaks
- **Surge Pricing Preparation:** Anticipate high-demand periods
- **Operational Forecasting:** 24–48 hour demand visibility

---

## 📊 Deliverables Included

- 📓 Jupyter Notebook (EDA + Modeling)
- 📄 Final Project Report (PDF)
- 📊 Power BI Interactive Dashboard
- 🎤 Business Presentation (PPT)

These deliverables demonstrate **technical execution + stakeholder communication**.

---

## 🚀 Future Enhancements

- Integrate weather and holiday data
- Extend forecasting window to multi-month analysis
- Deploy model using Flask / FastAPI
- Add Power BI dashboard screenshots to this README
- Automate forecasting pipeline

---

## 🧾 Conclusion

This project demonstrates a complete, real-world **data analytics workflow**:
- Data preprocessing
- Insight-driven EDA
- Business-aligned feature engineering
- Machine learning modeling
- Clear storytelling through visuals and reports

It reflects the mindset of an analytics professional who understands **both data and decision-making**.

---

### 👤 Author  
**Data Analytics Intern**  
Focused on turning raw data into actionable business insights.
