# 📊 Customer Churn Analysis & Prediction Dashboard

## 🔹 Project Overview
This project analyzes customer churn behavior using machine learning and delivers actionable business insights through an interactive Power BI dashboard.

The objective is to identify churn drivers and predict high-risk customers to support proactive retention strategies.

---

## 🎯 Business Objectives
- Identify factors contributing to customer churn
- Build a predictive churn model
- Enable data-driven retention strategies
- Deliver executive-level insights via dashboard

---

## 📂 Dataset
- Telco Customer Churn Dataset
- 7,032 customer records
- 20+ features including contract type, tenure, services, and billing information

---

## 🛠 Tools & Technologies
- Python (Pandas, NumPy)
- Scikit-learn
- Logistic Regression (Weighted)
- Power BI
- Git & GitHub

---

## 🔍 Data Preprocessing
- Handled missing values
- Converted categorical features using one-hot encoding
- Created engineered features:
  - Tenure Group (New / Medium / Loyal)
  - Charge Group (Low / Medium / High)
- Removed customer ID
- Balanced model using weighted logistic regression

---

## 🤖 Model Details
Model Used: Weighted Logistic Regression  
Reason: Handles class imbalance effectively  

### 📈 Model Performance
- Accuracy: 73%
- Recall (Churn): 79%
- Confusion Matrix Evaluated
- Feature Importance Extracted

---

## 📊 Key Business Insights
- 42% churn among month-to-month customers
- New customers show highest churn risk
- High charge segment is price sensitive
- 2,889 customers predicted at high risk
- Long-term contracts significantly reduce churn

---

## 📊 Dashboard Features
- Executive KPIs (Total Customers, Churn Rate, High-Risk Customers)
- Churn Rate by Contract Type
- Churn Rate by Tenure Group
- Churn Rate by Pricing Segment
- Interactive filters
- Model transparency panel
  
---

## 📊 Dashboard Preview

![Customer Churn Dashboard](images/dashboard_preview.png)


---

## 💡 Business Impact
This solution enables targeted retention campaigns instead of generic outreach, reducing revenue loss and improving customer lifetime value.

---

## 📁 Project Structure
