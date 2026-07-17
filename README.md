# 🏗️ Predicting Concrete Compressive Strength Using Support Vector Regression (SVR)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange.svg)](https://scikit-learn.org/)

[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

## 📌 Project Overview
In the construction sector, traditional concrete strength testing requires standard curing periods of up to 28 days, leading to significant time and cost inefficiencies. Furthermore, concrete strength is determined by complex, non-linear chemical interactions between its components, making traditional linear analysis methods insufficient.

This project develops a highly accurate predictive model using **Support Vector Regression (SVR)** to forecast concrete compressive strength based on its mixture components and curing time. By relying on Structural Risk Minimization (SRM) and the epsilon-insensitive tube approach, SVR provides a robust alternative to physical testing.

## 📊 Dataset & Preprocessing
The model utilizes the benchmark Concrete Compressive Strength dataset (Yeh, 1998). The dataset initially contained 1030 observations; 25 duplicate rows were identified and removed, resulting in a clean dataset of 1005 observations.

* **Input Features (8):** Cement, Blast Furnace Slag, Fly Ash, Water, Superplasticizer, Coarse Aggregate, Fine Aggregate (all in kg/m³), and Age (days).
* **Target Variable:** Compressive Strength (MPa).

**Key Preprocessing Steps:**
1. **Log Transformation:** The original 'Age' distribution was heavily right-skewed with a dominant spike at 28 days. A log transformation was applied to achieve a symmetric distribution.
2. **Feature Scaling:** Since SVR is highly distance-sensitive, all features were standardized using `StandardScaler`.

## 🔬 Methodology & Modeling
The dataset was split into training and test sets using an 80/20 ratio (824 train, 206 test) with a fixed random state. 

* **Baseline Model:** An initial SVR model using the default Radial Basis Function (RBF) kernel achieved an R² of 0.77 (RMSE = 7.69 MPa).
* **Hyperparameter Optimization:** A systematic search was conducted using `GridSearchCV` with 5-fold cross-validation. 
* **Optimal Parameters:** The best parameter combination was identified as `C = 100`, `gamma = 0.1`, and `epsilon = 1`.

## 📈 Results & Evaluation
The optimized SVR model with the RBF kernel demonstrated superior ability to capture non-linear relationships compared to other kernels. 

**Final Model Performance (Test Set):**
* **R² Score:** 0.90
* **RMSE:** 5.12 MPa
* **MAE:** 3.39 MPa

*Kernel Comparison:* The RBF kernel (R² = 0.90) significantly outperformed both the Linear kernel (R² = 0.83, RMSE = 6.69) and the Polynomial kernel (R² = 0.80, RMSE = 7.23). 

## 📂 Repository Structure
```text
├── data/                   # Dataset and variables
├── notebooks/              # Jupyter notebooks containing EDA and SVR modeling
├── docs/                   # Full academic report and visualizations
└── README.md               # Project overview
