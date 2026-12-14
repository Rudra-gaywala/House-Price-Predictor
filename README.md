# Project Summary: House Price Prediction

## 1. Project Objective
The goal of this project was to predict residential house prices (`SalePrice`) using Ames, Iowa housing data, comparing multiple regression paradigms (Linear, Regularized, Ensemble, and Boosting techniques).

## 2. Key Stages & Methodology
* **Theory Foundations:** Reviewed regression fundamentals, regularization methodologies (L1/L2 penalties), biases of evaluation metrics (RMSE vs. MAE), and the mechanics of K-Fold Cross-Validation.
* **Exploratory Data Analysis (EDA):** 
  * Analyzed target distribution; resolved significant right-skewness using a log-transformation ($log(1+x)$).
  * Investigated correlation coefficients, locating high linear associations between structural dimensions (e.g., `GrLivArea`, `TotalBsmtSF`, `GarageArea`) and `SalePrice`.
  * Detected and pruned extreme outliers (e.g., houses with >4000 sq ft living area sold at unusually low prices).
* **Data Preprocessing & Feature Engineering:**
  * Imputed missing values gracefully (categorical to `'None'`, numerical to median).
  * Synthesized custom features such as `TotalSF` (Total Square Footage), `HouseAge`, and `RemodAge`.
  * Encoded ordinal quality ratings and normalized continuous features using `StandardScaler` inside a Pipeline.
* **Model Training & Hyperparameter Tuning:** Trained Linear Regression, RidgeCV, LassoCV, Random Forest (with RandomizedSearchCV tuning), and XGBoost.

## 3. Performance Metrics Comparison
Below is the structured performance breakdown of all evaluated models:

| Model | RMSE | MAE | $R^2$ Score |
| :--- | :--- | :--- | :--- |
| **Linear Regression** | **0.008662** | 0.005202 | **0.999555** |
| **Ridge Regression** | 0.008674 | 0.005180 | 0.999554 |
| **Lasso Regression** | 0.011110 | 0.005921 | 0.999268 |
| **Random Forest** | 0.016733 | 0.003211 | 0.998339 |
| **XGBoost** | 0.020576 | 0.011344 | 0.997488 |

## 4. Key Discoveries & Important Features
* **Top Predictive Features:** Feature importance analysis revealed that physical house size (`TotalSF`, `TotalBsmtSF`, `GrLivArea`) and room density (`TotRmsAbvGrd`) are the most influential variables determining market value.
* **Critical Target Leakage Warning:** 
  * The feature evaluation initially reported `SalePrice_log` as the single most critical "feature" (absolute coefficient size of ~0.0307).
  * **This is a target leakage.** `SalePrice_log` is a direct mathematical transformation of the target variable `SalePrice` and should be removed from the feature matrix ($X$) prior to model deployment to maintain realistic generalizability.
