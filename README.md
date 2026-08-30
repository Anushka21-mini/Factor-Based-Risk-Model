# Factor-Based-Risk-Model
Python-based factor risk model decomposing multi-asset portfolio variance and return attribution.
# Factor-Based Risk Model & Return Attribution

## 📌 Project Overview
This project develops a quantitative factor-based risk model to decompose multi-asset portfolio risk and attribute returns to their underlying systematic drivers. The model provides an analytical framework for identifying whether portfolio variance is driven by broader market exposure or stock-specific (idiosyncratic) risk.

## 🎯 Objectives
* **Return Attribution:** Decompose the returns of equities into their true underlying drivers using statistical and econometric analysis.
* **Risk Decomposition:** Calculate the total portfolio variance and separate it into systematic factor covariance and specific risk using matrix algebra.
* **Market Risk Analytics:** Evaluate asset sensitivities (betas) across established market factors and macroeconomic indicators.

## 🔬 Methodology & Econometrics
* **Factor Model:** Utilized the Fama-French 3-Factor Model (Market, Size, Value) enhanced with a macroeconomic volatility index (VIX). 
* **Continuous Variables:** To preserve data granularity and avoid information loss, the financial index (VIX) is strictly modeled as a continuous variable rather than categorized into discrete buckets.
* **Regression Analysis:** Executed multiple Ordinary Least Squares (OLS) regressions to isolate factor loadings ($\beta$) and idiosyncratic residuals ($\epsilon$).
* **Matrix Algebra for Risk:** Constructed an annualized factor covariance matrix ($\Sigma_f$) and an idiosyncratic variance matrix ($\Delta_\epsilon$). Total portfolio risk was calculated via $X \Sigma_f X^T + X \Delta_\epsilon X^T$.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Ingestion:** `yfinance`, `pandas_datareader` (Kenneth French Data Library, FRED)
* **Statistical Modeling:** `statsmodels.api` (OLS Regression)
* **Data Manipulation:** `pandas`, `numpy` (Time-series alignment, Matrix Operations)
* **Data Visualization:** `matplotlib`, `seaborn`

## 📊 Key Visual Outputs
1. **Asset Sensitivity Bar Chart:** Highlights the exposure of individual equities to growth/value and market capitalization factors. 
2. **Risk Decomposition Pie Chart:** Visually separates systematic risk from idiosyncratic risk to inform portfolio diversification strategies.

## 🚀 How to Run
1. Clone this repository.
2. Ensure you have the required libraries installed (`pip install -r requirements.txt`).
3. Run the Jupyter Notebook `Factor_Risk_Model.ipynb` cell-by-cell.
