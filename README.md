# 🏦 Bank Customer Churn Analysis – Risk Scoring & Retention Watchlist

*Finding out why credit card customers leave and which active customers are most likely to go next, using Python and Power BI.*

---

## 📌 Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Feature Engineering](#feature-engineering)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Key Findings](#key-findings)
- [Dashboard](#dashboard)
- [How to Run This Project](#how-to-run-this-project)
- [Final Recommendations](#final-recommendations)
- [Author & Contact](#author--contact)

---

## Overview

This project analyses churn among **10,127 credit card customers** of a bank. The workflow has two parts:

1. **Python (Pandas, Seaborn)** to clean the raw data, run EDA, and build a transparent, rule-based **risk score** and **customer segments**.
2. **Power BI** to turn the cleaned data into a three-page interactive dashboard: Overview, Churn Drivers, and Retention Watchlist.

The goal is to give a retention team a clear answer to two questions: *what drives churn?* and *who should we call first?*

---

## Business Problem

Losing a customer is far more expensive than keeping one. The bank has a **16.1% churn rate** and needs to:

- Understand which customer attributes and behaviours are linked to churn
- Separate real churn drivers from factors that barely matter (age, income, tenure)
- Identify customer segments with the highest attrition
- Build a simple, explainable risk score the business can use without a data science team
- Produce a prioritised list of **still-active** customers who show warning signs

---

## Dataset

- **Source:** Credit card customer data (`BankChurners.csv`), 10,127 rows × 23 columns
- **Target:** `Attrition_Flag` (`Existing Customer` = 8,500, `Attrited Customer` = 1,627)
- **Cleaned output:** `bank_churn_clean.csv`, 10,127 rows × 37 columns (used by Power BI)

| Group | Columns |
|---|---|
| Demographics | Customer_Age, Gender, Dependent_count, Education_Level, Marital_Status, Income_Category |
| Account | Card_Category, Months_on_book, Total_Relationship_Count, Credit_Limit |
| Behaviour | Months_Inactive_12_mon, Contacts_Count_12_mon, Total_Revolving_Bal, Avg_Utilization_Ratio |
| Transactions | Total_Trans_Amt, Total_Trans_Ct, Total_Amt_Chng_Q4_Q1, Total_Ct_Chng_Q4_Q1 |

---

## Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **Jupyter Notebook**
- **Power BI:** DAX measures, interactive slicers, multi-page dashboard
- **GitHub**

---

## Project Structure

```
Bank Customer Churn Analysis/
│
├── README.md
│
├── data/
│   ├── BankChurners.csv            # Raw data
│   └── bank_churn_clean.csv        # Cleaned + engineered data (Power BI source)
│
├── notebook/
│   └── Data_Clean_EDA.ipynb        # Cleaning, EDA, risk score, segmentation
│
├── dashboard/
│   └── bank_customer_churn_analysis.pbix
│
└── images/
    ├── 1_overview.png
    ├── 2_churn_drivers.png
    └── 3_retention_watchlist.png
```

---

## Data Cleaning & Preparation

All steps are in `notebook/Data_Clean_EDA.ipynb`.

- **Quality checks:** 0 missing values, 0 duplicate rows, `CLIENTNUM` confirmed unique
- **Dropped columns:**
  - Two `Naive_Bayes_Classifier_...` columns (pre-computed model outputs that would leak the target)
  - `Avg_Open_To_Buy` (equals `Credit_Limit − Total_Revolving_Bal`, so it is redundant)
- **Data types:** `CLIENTNUM` converted to text (it is an identifier, not a number); education, income and card category set as ordered categoricals so charts sort logically
- **"Unknown" values:** relabelled to **"Not Disclosed"** in `Education_Level`, `Marital_Status` and `Income_Category`. Rows were **kept**, and a `Has_Unknown_Demographic` flag was added for slicing (3,046 rows affected)
- **Logical error checks (all passed, 0 violations):** unrealistic age, tenure longer than adult life, non-positive credit limit, revolving balance above limit, utilization outside 0–1, negative transactions, utilization mismatch
- **Outlier review (IQR method):** outliers were found in credit limit (9.7%), transaction amount (8.8%) and a few others. They are **real customer behaviour, not errors**, so they were kept

---

## Feature Engineering

| Feature | Definition |
|---|---|
| `Churned` | 1 if Attrited Customer, else 0 |
| `Age_Group` | <30, 30-39, 40-49, 50-59, 60+ |
| `Tenure_Group` | ≤24, 25-36, 37-48, 49+ months |
| `Active_Member` | `Months_Inactive_12_mon ≤ 2` (54.7% of customers) |
| `Risk_Score` | Sum of four 0/1 warning flags (below), range 0–4 |
| `Risk_Tier` | **Low** (0–1), **Medium** (2), **High** (3–4) |
| `Segment` | Rule-based customer segment (below) |
| `*_Sort` columns | Numeric sort keys so Power BI orders categories correctly |

**Risk score: 1 point per signal**

| Flag | Rule |
|---|---|
| `Flag_LowTrans` | Fewer than 50 card transactions in 12 months |
| `Flag_DropQ4Q1` | Q4 transaction count below half of Q1 |
| `Flag_Inactive3` | 3 or more months inactive |
| `Flag_Contacts3` | 3 or more contacts with the bank |

**Segments** (applied in this order)

1. **High-Value Engaged:** transaction amount in the top quartile (≥ 4,741) **and** 70+ transactions
2. **Transactors (no revolving):** revolving balance = 0
3. **Low-Activity:** fewer than 50 transactions
4. **Core Revolvers:** everyone else

---

## Exploratory Data Analysis (EDA)

- **Class balance:** 83.9% retained vs 16.1% churned
- **Behaviour separates churners from stayers.** Attrited customers, compared with existing customers:

| Metric | Attrited | Existing |
|---|---|---|
| Avg transaction count | 44.9 | 68.7 |
| Avg Q4/Q1 transaction change | 0.55 | 0.74 |
| Avg inactive months | 2.69 | 2.27 |
| Avg contacts (12 mo) | 2.97 | 2.36 |
| Avg revolving balance | 672.82 | 1,256.60 |

- **Demographics are weak signals.** Churn is fairly flat across income (13.5%–17.3%) and tenure (14.9%–16.9%), and varies only modestly by age (8.7%–16.9%)

---

## Key Findings

1. **Product holding is the clearest driver.** Churn is highest with 1–2 products (25.6% and 27.8%) and falls to about 12% with 4 or more.
2. **Age, income and tenure barely matter.** None of them gives a clean retention lever.
3. **Behavioural decline predicts churn.** Customers who transact less, show a sharp Q4 drop, stay inactive, or contact the bank often churn much more.
4. **The risk score works as a ranking tool:**

   | Risk Score | Customers | Churn Rate |
   |---|---|---|
   | 0 | 2,078 | 2.3% |
   | 1 | 3,912 | 6.6% |
   | 2 | 2,673 | 19.3% |
   | 3 | 1,122 | 48.8% |
   | 4 | 342 | 75.4% |

   **High-risk tier:** 1,464 customers (14.5%) with a **55.1%** churn rate, against 16.1% overall.
5. **Segment churn rates:**

   | Segment | Customers | Churn Rate |
   |---|---|---|
   | Transactors (no revolving) | 2,048 | 40.1% |
   | Low-Activity | 2,167 | 23.8% |
   | High-Value Engaged | 2,241 | 5.4% |
   | Core Revolvers | 3,671 | 4.6% |

6. **Retention opportunity:** **658** high-risk customers are still active. They hold about **$0.90M** in revolving balance (**$896.6K**), roughly **92%** of it in the Low-Activity segment.

---

## Dashboard

The Power BI report (`dashboard/bank_customer_churn_analysis.pbix`) has three pages:

| Page | What it shows |
|---|---|
| **Overview** | KPI cards (customers, churned, churn rate, active member %, high-risk customers, balance at risk), churned vs retained donut, churn rate by risk tier. Slicers: Gender, Card Category, Income Category |
| **Churn Drivers** | Churn by relationship count, age group, income and tenure; attrited vs existing comparison table |
| **Retention Watchlist** | Churn by segment, risk score vs churn, an explanation of how the score works, and a customer-level watchlist table |

### Overview
![Overview](images/1_overview.png)

### Churn Drivers
![Churn Drivers](images/2_churn_drivers.png)

### Retention Watchlist
![Retention Watchlist](images/3_retention_watchlist.png)

---

## How to Run This Project

1. Clone the repository:

   ```bash
   git clone https://github.com/<AnasAliKhan5371>/bank-customer-churn-analysis.git
   cd bank-customer-churn-analysis
   ```

2. Install the dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Open the notebook and run all cells:

   ```bash
   jupyter notebook notebook/Data_Clean_EDA.ipynb
   ```

   > The notebook reads `BankChurners.csv` and writes `bank_churn_clean.csv`. Adjust the file paths to point to the `data/` folder if needed.

4. Open the dashboard in **Power BI Desktop**:
   - `dashboard/bank_customer_churn_analysis.pbix`
   - If the data source path is broken, go to *Transform data → Data source settings* and point it at `data/bank_churn_clean.csv`.

---

## Final Recommendations

- **Cross-sell early.** Move 1–2 product customers toward 3–4 products; churn drops from about 26–28% to about 12%.
- **Work the watchlist first.** Contact the 658 active high-risk customers, starting with the Low-Activity segment where most of the exposure sits.
- **Re-engage "Transactors" with no revolving balance.** At 40.1% churn, this is the highest-risk segment and may need a different offer, such as rewards or a balance-transfer incentive.
- **Trigger alerts on behaviour, not demographics.** Monitor Q4-vs-Q1 transaction drops, rising inactive months and repeat contacts.
- **Review service contacts.** Customers with 3 or more contacts churn more, so repeated contact may signal unresolved problems.

---

## Author & Contact

**Anas Ali Khan**
Data Analyst
📧 Email: anasalikhan951@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/anas-ali-khan-1090x/)

