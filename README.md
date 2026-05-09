# 🚗 Car Price Prediction (Machine Learning Project)

## 📌 Project Overview
This project predicts the price of used cars using Machine Learning regression models. It includes end-to-end workflow from data cleaning to model evaluation.

---

## 📊 Dataset
- Source: Kaggle / Car dataset
- Features:
  - Make
  - Model
  - Year
  - Kilometer
  - Fuel Type
  - Transmission
  - Engine
  - Power
  - Torque
  - Dimensions (Length, Width, Height)
  - Seating Capacity
  - Fuel Tank Capacity

- Target:
  - Price

---

## ⚙️ Workflow

### 1. Data Understanding
- Checked dataset structure
- Identified target variable (Price)
- Analyzed feature types

### 2. Exploratory Data Analysis (EDA)
- Price distribution analysis
- Correlation heatmap
- Feature relationships with price

### 3. Data Cleaning
- Handled missing values
- Converted engine and power columns
- Treated outliers in Price and Kilometer
- Removed irrelevant features

### 4. Feature Engineering
- One-hot encoding for categorical variables
- Feature scaling using StandardScaler
- Train-test split

### 5. Model Building
- Linear Regression
- Ridge Regression
- Lasso Regression

### 6. Model Evaluation
Metrics used:
- MAE
- RMSE
- R² Score

---

## 🏆 Results

| Model | R² Score |
|------|----------|
| Linear Regression | 0.39 |
| Ridge Regression | 0.83 |
| Lasso Regression | 0.83 |

👉 Best Model: **Ridge Regression**

---

## 🧠 Key Insights
- Car price strongly depends on size features (Length, Width)
- Engine power is an important predictor
- Dataset is right-skewed
- Ridge regression handled multicollinearity best

---

## 📦 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

---

## 💾 Model Saving
- Ridge model saved using joblib
- Scaler saved for future predictions

---

## 🚀 Future Improvements
- Hyperparameter tuning
- Feature selection optimization
- Deploy using Flask / Streamlit
- Add real-time prediction API

---

## 👨‍💻 Author
- ML Engineer (Beginner Project)
- Built for learning end-to-end ML pipeline