# Comparative Analysis of Time-Series Forecasting Models
**Project:** Forecasting University of Alabama Enrollment (1971–1992)

## 📌 Project Overview
This project implements and evaluates **5 different time-series forecasting algorithms** to predict student enrollment trends. The objective is to identify the most robust model by comparing error metrics across linear, stochastic, and fuzzy logic approaches.

## 🛠️ Methods & Tech Stack
*   **Language:** Python
*   **Libraries:** `statsmodels`, `scikit-learn`, `pyFTS`, `matplotlib`, `pandas`
*   **Models Implemented:**
	1.  **Simple Linear Regression:** Baseline model for trend detection.
	2.  **Holt-Winters Exponential Smoothing:** (Additive & Multiplicative) for level and trend adaptation.
	3.  **ARIMA (1,1,1):** Box-Jenkins method with differencing for non-stationary data.
	4.  **Fuzzy Time Series (Chen's Model):** Handling uncertainty using fuzzy logic sets.

## 📊 Comprehensive Model Evaluation
The models were evaluated using **MSE** (Mean Squared Error), **RMSE** (Root Mean Squared Error), **MAE** (Mean Absolute Error), and **MAPE** (Mean Absolute Percentage Error).

| Model Strategy | MSE | RMSE | MAE | MAPE | Key Findings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Linear Regression** | 821,815 | 906.54 | N/A | ~4.9% | High error. Captures long-term trend but fails to model local fluctuations [1]. |
| **Holt-Winters (Additive)** | 272,431 | 521.95 | **433.92** | **2.64%** | **Best MAE & MAPE**. Excellent adaptation to recent trends ($\alpha=1.0$) [2]. |
| **Holt-Winters (Multiplicative)**| 281,109 | 530.20 | 442.42 | 2.69% | Slightly higher error than Additive due to lack of strong seasonal variation [3]. |
| **ARIMA (1,1,1)** | **271,323** | **520.89** | 445.96 | 2.76% | **Best MSE & RMSE**. Statistically robust (ADF test passed, $p < 0.05$) [4, 5]. |
| **Fuzzy Time Series (Chen)** | N/A | 638.37 | 498.81 | 3.11% | Good performance without strict statistical assumptions, suitable for linguistic data [6]. |

> **Note:**
> *   **MSE/RMSE** penalizes large errors more heavily (useful for detecting outliers).
> *   **MAE/MAPE** provides a more interpretable measure of average error magnitude.

## 💡 Key Insights
1.  **ARIMA vs. Holt-Winters:**
	*   **ARIMA (1,1,1)** achieved the lowest **RMSE (520.89)**, making it the most statistically accurate model for minimizing large deviations [5].
	*   **Holt-Winters (Additive)** achieved the lowest **MAPE (2.64%)**, indicating it is the most stable model for percentage-based accuracy [2].
	*   Since the dataset has a trend but no seasonality, the *Additive* model outperformed the *Multiplicative* one [3].

2.  **Linear Regression Limitations:**
	*   While achieving moderate variance explanation, it had the highest RMSE (~906), proving that a simple linear line cannot capture the cyclical fluctuations of enrollment data [1].

3.  **Fuzzy Time Series Potential:**
	*   With a MAPE of **3.11%**, FTS proved to be a competitive non-parametric alternative, effective for handling uncertainty without requiring the strict stationarity assumptions of ARIMA [7].

## 📂 Repository Structure
*   `notebooks/`: Jupyter notebooks with full implementation and visualization.
*   `reports/`: PDF technical reports containing detailed mathematical explanations and residual analysis.
*   `data/`: University of Alabama enrollment dataset (1971-1992).
