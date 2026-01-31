# 🏪 Rossmann Retail Sales Prediction (Regression)

## 📌 Project Type
**EDA + Regression (Supervised Machine Learning)**

## 👤 Contribution
✅ Individual Project  
**Author:** Ajaya Kumar Pradhan

---

## 🔥 Project Overview
Rossmann is one of Europe’s largest drug store chains with 3,000+ stores across 7 countries.  
Store managers need to forecast daily sales up to 6 weeks ahead to optimize:
- Inventory planning
- Staff scheduling
- Promotion strategies
- Business operations

Since sales depend on multiple factors such as promotions, holidays, competition distance, store type, and customer footfall, building a reliable forecasting model can reduce uncertainty and improve business efficiency.

---

## 🎯 Problem Statement
Rossmann operates thousands of retail drug stores, and store sales are impacted by a variety of factors such as promotions, holidays, competition distance, store type, assortment, and seasonal demand.  
The objective of this project is to build a robust Machine Learning regression model that can accurately forecast daily sales for Rossmann stores based on historical sales and store information.

---

## 📂 Dataset Information
The project uses two datasets:
1. **Rossmann Stores Data.csv** (Transactional Data)
2. **store.csv** (Store Metadata)

### ✅ Target Variable
- **Sales** → Daily sales made for the store

### ✅ Key Features
- Customers (footfall)
- Promo / Promo2 (promotion status)
- Open (store open/closed)
- StateHoliday, SchoolHoliday
- StoreType, Assortment
- CompetitionDistance
- CompetitionOpenSinceMonth/Year

---

## 🧠 Project Workflow (End-to-End)
✅ 1. Data Loading & Merging  
✅ 2. Data Cleaning & Missing Value Handling  
✅ 3. Feature Engineering (Date-based & business features)  
✅ 4. Exploratory Data Analysis (15+ charts using UBM Rule)  
✅ 5. Hypothesis Testing (3 statistical tests)  
✅ 6. Feature Processing Pipeline (OneHotEncoding + Imputation)  
✅ 7. Model Training (3 Regression Models)  
✅ 8. Cross Validation & Hyperparameter Tuning  
✅ 9. Model Explainability (Feature Importance + SHAP)  
✅ 10. Save & Load Model (Deployment Ready)

---

## 📊 EDA Highlights (Business Insights)
- **Customers have strong positive correlation with Sales**
- **Promo days significantly improve sales**
- **Sales vary across StoreType and Assortment**
- **Seasonality and weekday patterns influence revenue**
- **CompetitionDistance can affect sales depending on locality**

---

## ⚙️ Models Implemented
| Model | Type | Purpose |
|------|------|---------|
| Linear Regression | Baseline | Simple benchmark model |
| Random Forest Regressor | Ensemble | Captures non-linear patterns |
| Gradient Boosting Regressor | Ensemble | Improves performance on structured data |

✅ Best model selected using **RMSE, MAE, R²** and validation performance.

---

## 📈 Evaluation Metrics (Business Meaning)
- **MAE (Mean Absolute Error):** Avg daily sales error → useful for routine planning  
- **RMSE (Root Mean Squared Error):** Penalizes large errors → ensures fewer major prediction failures  
- **R² Score:** Measures how well model explains sales variability  

---

## 🚀 Deployment Ready Output
✅ Full pipeline is saved as:
- `rossmann_best_model.pkl`

✅ The notebook can run end-to-end without errors in one go.

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- SHAP
- Joblib

---

## 📌 Results
✅ Achieved strong predictive performance after:
- feature engineering  
- cross-validation  
- hyperparameter tuning  

---

## 📌 Future Work
- Include time series forecasting approach (Prophet / SARIMA)
- Add lag features and rolling sales averages
- Deploy model using FastAPI + Streamlit

---

## 🔗 GitHub Link
👉 https://github.com/Ajaya210

---

## ⭐ If you like this project, give it a Star!
