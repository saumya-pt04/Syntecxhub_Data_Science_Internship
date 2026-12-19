# Syntecxhub_Data_Science_Internship
Data Science Internship projects completed at Syntecxhub, covering data cleaning, preprocessing, exploratory analysis, and reporting using Python and Pandas.
# Syntecxhub Data Science Internship

This repository contains my weekly Data Science internship projects completed at **Syntecxhub**, built using Python, Pandas, and Google Colab.

## Projects Overview

| Task | Project | Status | Links |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Cleaning Utility (`messy_sales_data_500_rows.csv`) | Completed | [Folder](./Task_1_Data_Cleaning_Utility) |
| **Task 2** | *Upcoming* | Pending | — |
| **Task 3** | *Upcoming* | Pending | — |
| **Task 4** | *Upcoming* | Pending | — |

---

## Task 1: Data Cleaning Utility
Cleaned and prepared a messy 500-row sales dataset (`messy_sales_data_500_rows.csv`) in Google Colab using Python and Pandas.

### Key Steps Performed
1. Standardized messy column names (removed extra spaces, hyphens, and symbols).
2. Dropped 5 completely blank rows and handled missing values across all columns.
3. Removed 25 duplicate order records (`500 → 470` unique rows).
4. Standardized text casing/whitespace and split `Customer_Name` into `First_Name` & `Last_Name`, and extracted `Email_Domain` from `Email_Address`.
5. Cleaned currency formatting (`$`, `,`) in `Total_Amount`, parsed mixed `Order_Date` formats into `datetime`, and converted `Order_ID` to integer.
6. Added derived features (`Order_Year`, `Order_Month`) and generated summary sales metrics by region and product category.
7. Exported the cleaned dataset (`messy_sales_data_500_rows_cleaned.csv`, `470 rows × 13 columns`).

### Files in `Task_1_Data_Cleaning_Utility/`
* `task-1.ipynb` — Google Colab notebook with code and outputs
* `messy_sales_data_500_rows.csv` — Raw messy dataset
* `messy_sales_data_500_rows_cleaned.csv` — Cleaned output dataset
* `Syntecxhub_Task_1_Data_Cleaning_Report.pdf` — Task 1 internship report

---

## Tech Stack
* Python
* Pandas & NumPy
* Google Colab

## Author
**Saumya Patel** — [GitHub](https://github.com/saumya-pt04) | B.Tech CSE (AI & Data Science), Marwadi University
