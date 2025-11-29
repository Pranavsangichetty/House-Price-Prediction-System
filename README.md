# 🚀 House Price Prediction System (Regression + ML Pipeline)

## 📌 Project Overview

This project focuses on building an end-to-end regression system to predict house prices based on multiple property attributes such as size, location, renovation year, quality score and ownership details. The objective is to develop a predictive model that estimates pricing accurately and extracts business insights from real estate data.

The project demonstrates a complete data science workflow including data preprocessing, feature engineering, model training, model comparison and performance evaluation.

---

## 🎯 Objectives

* To build a regression model that predicts house prices

* To identify key variables influencing property value

* To perform feature engineering and preprocessing pipelines

* To compare baseline and advanced regression models

* To evaluate performance using industry-standard metrics

---

## 🧼 1. Data Cleaning

* Converted numerical features stored as strings into valid numerical format

* Handled missing values using statistical imputations

* Removed ID and non-informative columns

* Treated inconsistent categories and invalid values

* Prepared dataset for modeling and analysis

---

## 🔍 2. Exploratory Data Analysis (EDA)

EDA was performed to understand pricing patterns and correlations:

* Distribution of house prices

* Relationship between house size and sale price

* Impact of building year on pricing

* Neighborhood-wise price trends

* Correlation heatmaps between numerical variables

* Outlier detection using visualization techniques

---

## 🛠 3. Feature Engineering

To optimize model learning:

* One-Hot Encoding for categorical features

* Standardization of numerical variables

* Feature selection based on importance and correlation

* Handling multicollinearity

* Creation of structured training datasets

---

## ⚙️ 4. Regression Models Used

### Baseline Model

* **Linear Regression**

### Advanced Model

* **XGBoost Regressor**

Models were implemented using **scikit-learn Pipelines** to ensure reproducibility and clean preprocessing.

---

## 📊 5. Model Evaluation

Performance was evaluated using:

| Metric   | Description                |
| -------- | -------------------------- |
| RMSE     | Measures prediction error  |
| R² Score | Measures explanatory power |

Models were compared to identify the best estimator.

---

## 🔍 6. Key Insights

The analysis revealed:

* Larger houses sell at significantly higher prices

* Neighborhood location strongly affects value

* Newer constructions tend to be priced higher

* Higher-quality materials increase property valuation

* Outliers heavily influence pricing predictions

---

## 🧩 7. Technologies Used

* Python

* Pandas & NumPy

* Matplotlib & Seaborn

* Scikit-Learn

* XGBoost

* Joblib

* Jupyter Notebook
