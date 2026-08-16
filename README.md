# 📊 End-to-End Customer Cohort & Churn Prediction Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#-license)

An end-to-end data science project evaluating customer behavioral cohorts and building machine learning models to predict customer churn. This project translates analytical insights into quantifiable financial value, identifying critical churn drivers and evaluating business revenue protection.

---

## 📌 Executive Summary

* **Business Problem**: Customer churn directly diminishes long-term customer lifetime value (CLV) and recurring revenue streams. Retaining existing customers is significantly more cost-effective than acquiring new ones.
* **Core Objective**: Build predictive machine learning models to identify high-risk churn customers and quantify the maximum revenue that can be safeguarded through targeted retention interventions.
* **Key Outcome**: The **Decision Tree** model achieved the highest commercial impact under class-imbalanced conditions, effectively protecting **$1,271,814.00 (49.65%)** out of $2.56M potential revenue at risk.

---

## 📂 Dataset & Data Source

The analysis uses customer transactional and behavioral data sourced from Kaggle:
* **Dataset Link**: [E-Commerce Customer Churn Dataset on Kaggle](https://www.kaggle.com/datasets/shriyashjagtap/e-commerce-customer-for-behavior-analysis/data)
* **Key Features**: Transaction history (`quantity`, `total_purchase_amount`, `monetary_total`), engagement metrics (`recency_days`, `frequency_count`, `returns`), and customer profile demographics (`customer_age`, `age`).

> **Note**: Raw CSV files are excluded from this repository via `.gitignore` to maintain a lightweight footprint. Please download the dataset directly from Kaggle to replicate the notebook.

---

## 🛠️ Project Architecture & Pipeline

1. **Data Preprocessing & Cohort Analysis**: Cleaning, handling missing values, RFM feature engineering, and tracking customer cohort retention over time.
2. **Model Training & Benchmark**: Training multiple classification algorithms:
   * Logistic Regression (Baseline)
   * Decision Tree
   * Random Forest
   * LightGBM
   * XGBoost
3. **Model Evaluation**: Evaluating models using class-imbalance resilient metrics (PR-AUC, Recall) and multi-model Confusion Matrix visualization.
4. **Financial Impact Assessment**: Mapping prediction outputs to customer monetary values to compute total safeguarded revenue.
5. **Feature Importance Analysis**: Extracting key decision drivers across model architectures.

---

## 📈 Key Findings & Performance Metrics

### 1. Business Financial Impact Comparison

| Model | Total Revenue at Risk ($) | Safeguarded Revenue ($) | Protection Rate (%) |
| :--- | :---: | :---: | :---: |
| **Decision Tree (Champion)** | **$2,561,687.00** | **$1,271,814.00** | **49.65%** |
| **Logistic Regression (Baseline)** | $2,561,687.00 | $923,329.00 | 36.04% |
| **XGBoost** | $2,561,687.00 | $911,571.00 | 35.58% |
| **LightGBM** | $2,561,687.00 | $860,462.00 | 33.59% |
| **Random Forest** | $2,561,687.00 | $184,402.00 | 7.20% |

### 2. Feature Importance Matrix (%)

| Feature | Decision Tree | LightGBM | Logistic Regression | Random Forest | XGBoost |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`recency_days`** | **39.81%** | **22.87%** | 3.42% | **21.35%** | **15.49%** |
| **`total_purchase_amount`** | 15.04% | 24.07% | 1.73% | 22.40% | 15.32% |
| **`monetary_total`** | 11.93% | 21.77% | 1.68% | 21.63% | 15.32% |
| **`customer_age`** | 5.04% | 16.57% | 43.96% | 9.28% | 13.77% |

---

## 📷 Key Visualizations

### 1. Multi-Model Performance & Confusion Matrix Comparison
![Confusion Matrix Comparison](data_visualization/Confusion%20Matrix%20All%20Models.png)
* **Insight**: Multi-model Confusion Matrix evaluation displaying true vs. false predictions across baseline and tree-based classification models under class-imbalanced conditions.

### 2. Feature Importance Matrix Across Architectures
![Feature Importance Comparison](data_visualization/Feature%20Importance%20All%20Models.png)
* **Primary Churn Driver**: Across all tree-based architectures, **`recency_days`** is the single most dominant predictor of customer churn, followed by historical monetary spending (`total_purchase_amount` and `monetary_total`).
---

## 🚀 Strategic Recommendations & Action Plan

1. **Automated Recency Triggers**: Implement automated CRM alerts when a customer’s `recency_days` crosses critical thresholds to trigger personalized re-engagement campaigns (e.g., win-back discount vouchers) before full churn occurs.
2. **High-Value Customer Prioritization**: Allocate retention marketing budgets dynamically toward high-spending customer segments (`monetary_total`), as losing these customers results in disproportionate financial loss.
3. **Model Deployment**: Deploy the Decision Tree model into the staging CRM pipeline to flag at-risk accounts on a weekly scoring schedule.

---

## 💻 How to Run Locally

```bash
# 1. Clone the repository
git clone [https://github.com/jihandewana/Portfolio_Customer-Cohort_Churn-Prediction-Analysis.git](https://github.com/jihandewana/Portfolio_Customer-Cohort_Churn-Prediction-Analysis.git)
cd Portfolio_Customer-Cohort_Churn-Prediction-Analysis

# 2. Set up a Virtual Environment
python -m venv .venv

# Activate Virtual Environment:
# On Windows (Command Prompt / PowerShell):
.venv\Scripts\activate
# On macOS / Linux:
source .venv/bin/activate

# 3. Install Required Dependencies
pip install -r requirements.txt

# 4. Launch Jupyter Notebook / VS Code
jupyter notebook
```
---

## 📜 License

Distributed under the MIT License.

## 📓 Kaggle Notebook

[View Interactive Notebook on Kaggle](https://www.kaggle.com/code/jihandewana/customer-churn-cohort-analysis)
