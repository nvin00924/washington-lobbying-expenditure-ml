# washington-lobbying-expenditure-ml

# Washington State Lobbying Expenditure Analysis & Predictive Modeling

**Author:** Navin Doobay  

An end-to-end data science project analyzing 10+ years of **Washington State Public Disclosure Commission (PDC)** lobbying filings (2016–2026) to predict whether a lobbyist filer will report high aggregated employer-related expenditures in the following calendar month—and investigating how real-world filing delays create look-ahead leakage in time-series models.

---

## Project Overview

Public lobbying disclosures offer rich insight into political spending, but monthly reporting data comes with practical quirks: multiple rows per report, negative sub-lobbyist compensation adjustments, irregular filing intervals, and widespread submission delays.

This project walks through:
1. **Data Auditing & Aggregation:** Reconciling 335,648 raw rows across 89,439 reports, isolating `Employer` records (246,209 rows), and aggregating spending to the **lobbyist filer (`filer_id`) and reporting-month** level (89,437 filer-months).
2. **Chronological Feature Engineering:** Constructing strictly consecutive calendar-month lag features (`prev_month_net_total`, `prev_3_month_avg`, `expenditure_change`) and defining a training-only 75th-percentile threshold (`$6,814.38`) to classify high next-month expenditure, conditional on a next-month filing record existing.
3. **Look-Ahead Leakage Investigation:** Discovering that **95.51%** of filer-month observations had their latest initial filing timestamp (`latest_first_filed_at`) recorded *after* the next calendar month had already started.
4. **Point-in-Time Re-Evaluation:** Filtering to on-time filings and reconstructing historical lag features strictly from prior reports submitted before each prediction date (`3,564` on-time observations with known next-month outcomes).

---

## Key Results (On-Time Point-in-Time Evaluation)

Models were evaluated on a chronological test set (`2024-09-01` to `2026-08-01`, `809` on-time filer-months) against a majority-class baseline:

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | High-Spend Months Caught |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline (Most Frequent)** | 78.12% | 0.00% | 0.00% | 0.00% | — | 0 / 177 |
| **Logistic Regression (6 Features)** | 94.44% | 89.76% | 84.18% | 86.88% | 96.27% | 149 / 177 |
| **Random Forest (6 Features)** | 95.18% | 90.59% | **87.01%** | **88.76%** | **96.09%** | **154 / 177** |
| **Random Forest (Compensation Only)** | **95.18%** | **91.07%** | 86.44% | 88.70% | 94.73% | 153 / 177 |

![Model Performance Comparison on On-Time Lobbying Filings](model_comparison.png)

### Key Takeaways
* **Timestamp validation prevented inflated benchmarks:** Without filtering late filings, models appeared stronger (`98.16%` ROC-AUC on the full dataset) because features inadvertently incorporated data reported weeks after the prediction cutoff.
* **Single-feature parsimony:** Current-month `compensation` alone accounted for the vast majority of predictive power. The **Compensation-Only Random Forest** matched the full six-feature model's accuracy (`95.18%`) and F1-score (`88.70%` vs. `88.76%`) while achieving the highest precision (`91.07%`).

---

## Repository Structure

```text
├── Lobbying_Expenditure_Analysis_and_Predictive_Modeling.ipynb   # Full analysis & modeling notebook
├── model_comparison.png                                          # Final model comparison chart
├── requirements.txt                                              # Python dependencies
└── README.md                                                     # Project documentation
```

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd washington-lobbying-expenditure-ml
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Download the dataset:**
   * Download the **Lobbyist Compensation and Expenses by Source** dataset (Washington State PDC) from [Data.gov](https://data.gov).
   * Place the Excel export inside a local `data/` folder as `data/lobbying_data.xlsx` (the notebook automatically caches it as `data/lobbying_data.parquet` after the first run for fast reloading).
4. **Run the notebook:**
   ```bash
   jupyter notebook Lobbying_Expenditure_Analysis_and_Predictive_Modeling.ipynb
   ```

---

## Scope & Limitations

* **Initial timestamp proxy:** On-time availability was determined using `latest_first_filed_at` (the latest initial submission timestamp in each filer-month), which does not capture subsequent report amendments.
* **Conditional target:** Missing next-month records were excluded rather than imputed as `$0`, meaning predictions reflect high spending *given that a next-month report is filed*.
* **Registrant-level aggregation:** Financial figures were aggregated at the lobbyist filer (`filer_id`) level across associated `Employer` records rather than individual client (`employer_id`) accounts.
