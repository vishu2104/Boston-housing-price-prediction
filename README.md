# 🏠 Boston Housing Price Prediction Using Machine Learning

## 📌 Project Overview
This project focuses on predicting **house prices in Boston** using historical housing data and **machine learning regression techniques**. The goal is to analyze the factors affecting house prices and build an accurate predictive model to estimate median house values.

This project demonstrates an end-to-end **data science workflow**, from data exploration to model evaluation.

---

## 🎯 Problem Statement
House prices depend on multiple socio-economic and environmental factors. Accurate price prediction helps:
- Buyers and sellers make informed decisions
- Understand key drivers of housing prices
- Apply machine learning to real-world regression problems

The objective is to predict the **median value of owner-occupied homes** using various features.

---

## 🗂 Dataset Description
- **Dataset:** Boston Housing Dataset
- **Target Variable:** `MEDV` (Median house value)
- **Number of Features:** 13

### Key Features:
- CRIM – Per capita crime rate
- RM – Average number of rooms
- LSTAT – % lower status of population
- PTRATIO – Pupil-teacher ratio
- INDUS – Proportion of non-retail business acres
- NOX – Nitric oxide concentration

---

## 🛠 Tools & Technologies Used
- **Programming Language:** Python
- **Libraries:**
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn
- **Environment:** Jupyter Notebook

---

## 🔍 Project Workflow

### 1️⃣ Data Loading & Exploration
- Loaded the Boston Housing dataset
- Checked data types, shape, and missing values
- Performed statistical analysis of features

### 2️⃣ Exploratory Data Analysis (EDA)
- Analyzed feature distributions
- Visualized correlations using heatmaps
- Identified key features influencing house prices

### 3️⃣ Data Preprocessing
- Feature selection
- Train-test split
- Feature scaling where required

### 4️⃣ Model Building
Implemented and compared multiple regression models:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

### 5️⃣ Model Evaluation
Models were evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

---

## 🏆 Best Performing Model
The **Random Forest Regressor** achieved the best performance due to:
- Lower prediction error
- Ability to capture non-linear relationships
- Robust performance compared to linear models

---

## 📈 Key Insights
- Number of rooms (`RM`) has a strong positive impact on house prices
- Higher crime rates negatively affect housing values
- Tree-based models outperform linear regression models for this dataset

---

## 📁 Project Structure
