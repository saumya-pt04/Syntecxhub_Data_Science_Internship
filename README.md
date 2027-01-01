# Syntecxhub Data Science Internship

This repository contains my weekly Data Science internship projects completed at **Syntecxhub**, covering data cleaning, preprocessing, exploratory data analysis (EDA), data visualization, and reporting using Python, Pandas, Matplotlib, Seaborn, and Google Colab.

## Projects Overview

| Task | Project | Status | Links |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Cleaning Utility (`messy_sales_data_500_rows.csv`) | Completed | [Folder](./task_1_Data_Cleaning_Utility) |
| **Task 2** | Time Series, Category Charts & Statistical Analysis (`Sample - Superstore.csv`) | Completed | [Folder](./task_2_Data%20Visualization%20%26%20Statistical%20Analysis) |
| **Task 3** | Netflix / Media Dataset EDA (`netflix_titles_cleaned-v2_2.csv`) | Completed | [Folder](./task_3_Netflix_Media_EDA) |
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

### Files in `task_1_Data_Cleaning_Utility/`
* `task-1.ipynb` — Google Colab notebook with code and outputs
* `messy_sales_data_500_rows.csv` — Raw messy dataset
* `messy_sales_data_500_rows_cleaned.csv` — Cleaned output dataset
* `Syntecxhub_Task_1_Data_Cleaning_Report.pdf` — Task 1 internship report

---

## Task 2: Data Visualization & Statistical Analysis
Completed both **Project 1 (Time Series & Category Charts)** and **Project 2 (Statistical Plots & Distribution Analysis)** in Google Colab using the `Sample - Superstore.csv` dataset (`9,994 rows × 21 columns`, 2014–2017).

### Key Steps Performed
* **Project 1 — Time Series & Category Charts:**
  1. Parsed `Order Date` and plotted monthly, quarterly, and year-over-year (2014–2017) sales trend line charts.
  2. Built bar, horizontal bar, and grouped bar charts comparing sales and profit across Categories, Top 10 Sub-Categories, and Regions.
  3. Visualized revenue share by Category with a pie chart and exported all 8 high-resolution PNG charts (`300 DPI`) plus `summary.txt`.
* **Project 2 — Statistical Plots & Distribution Analysis:**
  1. Generated histograms and KDE curves for `Sales` and `Profit` to inspect distribution shapes.
  2. Created grouped boxplots by `Region` and `Category`, along with a zoomed-in KDE comparison of `Profit` across regions.
  3. Computed summary statistics (`mean`, `median`, `std`, `skewness`, `IQR`) and detected outliers using the IQR method, exporting 5 PNG charts (`300 DPI`) and `summary_project2.txt`.

### Files in `task_2_Data Visualization & Statistical Analysis/`
* `task-2-project-1.ipynb` — Project 1 notebook (Time Series & Category Charts)
* `task-2-project-2.ipynb` — Project 2 notebook (Statistical Plots & Distribution Analysis)
* `Sample - Superstore.csv` — Source dataset (`9,994` orders, 2014–2017)
* `Internship_Report_Task_2.pdf` — Complete Task 2 internship report
* `outputs/` — Project 1 PNG charts (`300 DPI`) & `summary.txt`
* `outputs_project2/` — Project 2 PNG charts (`300 DPI`) & `summary_project2.txt`

---

## Task 3: Netflix / Media Dataset EDA (Project 2)
Explored the cleaned Netflix catalog dataset (`netflix_titles_cleaned-v2_2.csv`, `8,789 rows × 10 columns`, **0 nulls**, **0 duplicates**, and **0 `'Unknown'` countries**) in Google Colab.

### Key Steps Performed
1. Preprocessed the raw Kaggle dataset (`netflix_titles.csv`): dropped unnecessary columns (`show_id`, `director`, `cast`, `description`), removed 17 rows with missing `date_added`/`rating`/`duration`, removed 1 duplicate row, extracted `year_added` & `month_added`, and imputed 829 missing `country` values using group-based mode imputation by `(type, listed_in)`.
2. Extracted numeric runtimes from `duration` (minutes for Movies, seasons for TV Shows) and checked distribution shapes.
3. Split and exploded the multi-label `listed_in` genre column so every genre is counted accurately.
4. Visualized content distribution by `type`, Top 10 genres, content growth over time (`year_added`), Top 10 release years, release year histogram, runtime distributions, content ratings, and Top 10 content-producing countries.
5. Exported 7 high-resolution PNG charts (`300 DPI`) and `summary_task3.txt`.

### Files in `task_3_Netflix_Media_EDA/`
* `task-3-project-2.ipynb` — Google Colab notebook with code and outputs
* `netflix_titles_cleaned-v2_2.csv` — Cleaned Netflix dataset (`8,789 rows × 10 columns`)
* `outputs_task3/` — 7 PNG charts (`300 DPI`) & `summary_task3.txt`

---

## Tech Stack
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

## Author
**Saumya Patel** — [GitHub](https://github.com/saumya-pt04) | B.Tech Computer Science & Engineering (AI & Data Science), Marwadi University
