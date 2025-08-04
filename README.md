# 🧹 Task 1: Data Cleaning – Mall Customer Segmentation Dataset

## 📊 Dataset Description
This dataset contains customer information from a shopping mall including:
- Customer ID
- Gender
- Age
- Annual Income (in $1000s)
- Spending Score (1–100)

The dataset had typical real-world issues like missing values and duplicates, which were resolved using basic data cleaning techniques.

---

## 🔧 Cleaning Summary

| Step | Action Taken |
|------|--------------|
| 1 | Removed duplicate rows |
| 2 | Filled missing `Age` value using median |
| 3 | Standardized text in the `Gender` column to lowercase |
| 4 | Renamed column headers to lowercase with underscores |
| 5 | Verified and corrected data types (e.g., Age as integer) |

---

## 📁 Files Included

- `clean_mall_data.ipynb` – Jupyter notebook with full cleaning process
- `mall_customers_cleaned.csv` – Final cleaned dataset
- `README.md` – This file

---

## ✅ Output Preview

| customerid | gender | age | annual_income_k$ | spending_score_1-100 |
|------------|--------|-----|------------------|-----------------------|
| 1          | male   | 19  | 15               | 39                    |
| 2          | female | 21  | 16               | 81                    |
| 3          | female | 21  | 17               | 6                     |
| 4          | male   | 23  | 18               | 77                    |
| 5          | female | 31  | 19               | 40                    |

---


