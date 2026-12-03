# Credit Card Fraud Detection Analysis

An end-to-end Data Analytics project focused on identifying fraudulent transaction patterns and designing a rule-based fraud alert system using Python and Power BI.

## Project Overview

Credit card fraud is a major challenge for financial institutions. This project analyzes historical credit card transactions to identify patterns associated with fraudulent behaviour.

The objective is to understand when, where, and under what transaction conditions fraud is more likely to occur, and translate these findings into actionable fraud monitoring rules.

**This is a pure Data Analytics project. No Machine Learning models are used.**

## Business Problem

**Which transaction patterns consistently signal fraudulent behaviour, and what triggers should be set in a real-time fraud alert system?**

The analysis focuses on:

- Transaction time patterns
- Transaction amount distributions
- Merchant category analysis
- High-risk combinations of transaction features
- Rule-based fraud alert classification

## Dataset

- **Source:** Kaggle – Credit Card Fraud Detection
- **Dataset:** FraudTrain.csv
- **Records:** 1,296,675 transactions
- **Fraudulent Transactions:** 7,506
- **Legitimate Transactions:** 1,289,169

Dataset Link: https://www.kaggle.com/datasets/kartik2112/fraud-detection

*Note: The raw dataset is not included in this repository due to its size. Download it from Kaggle to reproduce the analysis.*

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Jupyter Notebook | Analysis workflow |
| Power BI | Interactive dashboard development |

## Project Workflow

### 1. Data Understanding
- Explored dataset structure and dimensions.
- Examined data types and statistical summaries.
- Identified fraudulent and legitimate transactions.

### 2. Data Cleaning
- Checked missing values.
- Checked duplicate records and transactions.
- Validated transaction amounts.
- Prepared data for further analysis.

### 3. Feature Engineering
- Extracted transaction hour from transaction timestamp.
- Created transaction amount bands.
- Prepared additional analytical features for fraud analysis.

### 4. Exploratory Data Analysis (EDA)

Analyzed fraud patterns across:

- Transaction hours
- Transaction amount ranges
- Merchant categories
- Combinations of hour, amount and category

### 5. Fraud Alert Rule Development

Developed a rule-based risk classification system using historical transaction patterns.

Transactions were classified into four risk levels:

| Risk Level | Risk Score |

| Low        |          0 |
| Medium     |          1 |
| High       |          2 |
| Critical   |          3 |

## Key Findings

- Overall fraudulent transactions represent approximately **0.58%** of all transactions.
- Transaction hours **22 and 23** showed the highest fraud rates.
- Shopping Net, Misc Net and Grocery POS were among the categories with higher observed fraud rates.
- Certain combinations of transaction amount, hour and category showed very high historical fraud rates.

### High-Risk Transaction Patterns

| Transaction Pattern           | Historical Fraud Rate |

| 500–1K + 23:00 + Misc Net     | 97.18% |
| 500–1K + 22:00 + Misc Net     | 94.52% |
| 100–500 + 23:00 + Grocery POS | 93.04% |
| 1K–5K + 22:00 + Shopping Net  | 89.04% |

*These are historical patterns in the analyzed dataset, not guaranteed predictions of future fraud.*

## Fraud Alert System

A rule-based alert mechanism was developed to classify transactions into different risk levels.

| Risk Level | Fraud Rate |

| Low        | 0.36% |
| Medium     | 37.81% |
| High       | 80.44% |
| Critical   | 91.13% |

### Alert Performance

- Total Alert Transactions: 4,209
- Fraud Transactions Captured: 2,794
- Alert Precision: Approximately 66.38%
- Fraud Capture Rate: Approximately 37.22%

The results demonstrate that higher risk categories contain a substantially higher proportion of fraudulent transactions.

## Power BI Dashboard

The interactive Power BI dashboard contains three pages:

### 1. Home

Project overview and navigation.

![Home Dashboard](Home_SS.PNG)

### 2. Fraud Overview & Monitoring

Transaction monitoring, fraud KPIs and category-wise and time-based fraud analysis.

![Fraud Overview Dashboard](Fraud%20Overview_SS.PNG)

### 3. Fraud Patterns & Alert Intelligence

High-risk transaction patterns, risk combinations and fraud alert analysis.

![Fraud Patterns Dashboard](Fraud%20Patterns%20%26%20Alert%20Intelligence_SS.PNG)

## Repository Structure

credit-card-fraud-detection-analysis/
│
├── 01_data_understanding.ipynb
├── 02_data_cleaning.ipynb
├── 03_feature_engineering.ipynb
├── 04_eda_analysis.ipynb
├── 05_fraud_alert_rules.ipynb
│
├── Credit_Card_Fraud_Analytics_bi_deshboard.pbix
│
├── Home_SS.PNG
├── Fraud Overview_SS.PNG
├── Fraud Patterns & Alert Intelligence_SS.PNG
│
└── README.md
```

## How to Run the Project

1. Clone this repository:

 https://github.com/Himanshu-Agarwal-2414/credit-card-fraud-detection-analysis.git

2. Install Python and Jupyter Notebook.

3. Download the dataset from Kaggle.

4. Place the dataset in your project data folder.

5. Open the notebooks in Jupyter Notebook and execute them in sequence.

6. Open the `.pbix` file using Microsoft Power BI Desktop to explore the dashboard.

## Business Recommendations

Based on the historical analysis:

1. Apply enhanced transaction monitoring during late-night hours, particularly 22:00–23:00.
2. Prioritize review of high-value transactions in higher-risk merchant categories.
3. Use combinations of transaction time, amount and category to prioritize suspicious transactions for investigation.

## Project Limitations

- Analysis is based on historical transaction data.
- Rule-based alert results may vary with different transaction distributions.
- Historical fraud patterns do not guarantee future fraud detection.
- No machine learning or predictive modelling has been implemented.

## Author

**Himanshu Agarwal**

GitHub: https://github.com/Himanshu-Agarwal-2414

---

*If you find this project useful, feel free to explore the notebooks and Power BI dashboard.*
