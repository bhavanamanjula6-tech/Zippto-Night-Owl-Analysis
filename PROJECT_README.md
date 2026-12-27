# Zippto Night Owl – Data Analysis Project

## 1. Project Overview

This project analyzes Zippto's late-night food delivery business to understand whether night orders are profitable or causing financial losses.

The analysis focuses on customer behavior, order performance, refunds, delivery operations, contribution margins, and a free-delivery experiment.

## 2. Business Problem

Zippto wants to understand whether expanding late-night delivery operations is financially sustainable.

The main objective is to compare day and night performance and identify opportunities to improve profitability.

## 3. Dataset

The project uses the Zippto Night Owl v1.1 dataset.

Files used:
- orders.csv
- customers.csv
- stores.csv
- riders.csv
- experiment_assignment.csv
- cost_sheet.json
- cost_rider_by_hour.csv
- questions.md

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## 5. Data Cleaning

The following data preparation steps were performed:

- Removed exact duplicate rows.
- Removed test orders.
- Standardized city names.
- Converted timestamps into Indian Standard Time (IST).
- Separated delivered orders and refund records.
- Checked missing values and dataset consistency.

## 6. Business Analysis

Analyzed 12 business questions covering:

1. Total delivered orders.
2. Net GMV by city since launch.
3. Night order percentage.
4. Day vs night average order value.
5. On-time delivery performance.
6. Day vs night contribution margin.
7. City-wise night profitability.
8. Night customer repeat rate.
9. Day vs night refund rate.
10. Duplicate rows removed.
11. UTC timestamp records.
12. Free-delivery experiment performance.

## 7. Key Findings

- Total delivered orders after cleaning: 319,394
Delivered orders since launch: 175,041
Night orders since launch: 29,565.
- Night orders analyzed since launch: 29,565.
- Night contribution margin per order: approximately -₹20.99.
- Day refund rate: 1.83%.
- Night refund rate: 2.73%.
- Free-delivery experiment lift: 14.87%.

## 8. Visualizations

Created charts to compare:

- Day vs night contribution margin.
- City-wise night profitability.
- Day vs night refund rates.
- Night orders per assigned user across experiment groups.

## 9. Business Recommendations

- Review night store operating costs.
- Reduce night order refunds.
- Improve delivery operations.
- Identify cities with negative contribution margins.
- Evaluate free-delivery promotions based on profitability.

## 10. Project Files

- `notebooks/zippto_analysis.ipynb` – Analysis notebook.
- `notebooks/zippto_analysis.html` – Exported analysis report.
- `PROJECT_README.md` – Project documentation.

## 11. Conclusion

The analysis shows that night delivery has customer engagement potential, but current contribution margins indicate a profitability challenge.

Zippto