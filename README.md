# Employee Salary and Performance Study

An exploratory data analysis and Python data visualization project examining employee experience, salary distributions, work modes, and leave patterns using `pandas`, `numpy`, `matplotlib`, and `seaborn`.

**Author:** Pratim Das  
**GitHub:** [@Pratimds](https://github.com/Pratimds)  
**Notebook:** [Employee_Salary_Performance_Study.ipynb](https://github.com/Pratimds/Python-Data-Visualization-Project/blob/main/Employee_Salary_Performance_Study.ipynb)

---

## Project Objectives

- Load and inspect real employee HR/salary records from an Excel dataset (`Pratim_Das.xlsx`).
- Clean the dataset by removing duplicate records and imputing missing values consistently.
- Analyze workforce patterns across job levels, work modes, and departments.
- Build four clear, labeled visualizations using `matplotlib` and `seaborn`:
  1. **Strip Plot:** `Experience_Years` across each `Job_Level`.
  2. **Bar Plot:** Total `Leaves_Taken` summed by `Work_Mode`.
  3. **Box Plot:** `Monthly_Salary` distribution and outliers by `Department`.
  4. **Histogram:** Frequency distribution of `Leaves_Taken`.

---

## Dataset Description

- **File:** [`Pratim_Das.xlsx`](./Pratim_Das.xlsx)
- **Raw Records:** 2,000 rows × 8 columns (1,900 unique rows after deduplication)

| Column | Type | Description |
|---|---|---|
| `Employee_ID` | Categorical / String | Unique employee identifier |
| `Joining_Month` | Categorical / String | Month the employee joined |
| `Job_Level` | Categorical / String | Role level (`Junior`, `Senior`, `Director`) |
| `Department` | Categorical / String | Department (`Marketing`, `Finance`, `Sales`, `HR`, `Operations`, `IT`) |
| `Work_Mode` | Categorical / String | Work arrangement (`Office`, `Remote`) |
| `Experience_Years` | Numerical / Float | Years of professional experience |
| `Monthly_Salary` | Numerical / Float | Employee monthly salary |
| `Leaves_Taken` | Numerical / Float | Number of leaves taken |

---

## Data Cleaning Methodology

1. **Duplicate Removal:** Checked for duplicate rows (`100` duplicates found in the raw file) and removed them with `df.drop_duplicates().reset_index(drop=True)`, resulting in `1,900` unique employee records.
2. **Numerical Missing Value Imputation:** Missing values in numerical columns were replaced with each column's median (`Experience_Years`: `18.94`, `Monthly_Salary`: `93035.0`, `Leaves_Taken`: `15.0`).
3. **Categorical Missing Value Imputation:** Missing values in categorical columns were replaced with each column's mode (`Job_Level`: `Junior`, `Work_Mode`: `Remote`).
4. **Verification:** Re-checked `df.isnull().sum()` and `df.duplicated().sum()` to confirm `0` missing values and `0` duplicates remain before plotting.

---

## Visualizations Summary

1. **Strip Plot – Experience Years by Job Level**  
   Displays individual `Experience_Years` values grouped by `Job_Level` (`Junior`, `Senior`, `Director`). Experience spans roughly 2 to 39 years across roles, with `Junior` forming the largest employee segment.
2. **Bar Plot – Total Leaves by Work Mode**  
   Sums `Leaves_Taken` for each `Work_Mode` and annotates exact totals directly above the bars: `Remote` (`21,569` total leaves) and `Office` (`6,375` total leaves), reflecting the larger share of remote employees in the dataset.
3. **Box Plot – Monthly Salary by Department**  
   Compares `Monthly_Salary` distributions across all six departments (`Marketing`, `Finance`, `Sales`, `HR`, `Operations`, and `IT`), showing medians (~93,035), interquartile ranges, whiskers, and salary outliers.
4. **Histogram – Distribution of Leaves Taken**  
   Shows the distribution of `Leaves_Taken` (`bins=15` with KDE curve) across all 1,900 cleaned records, forming an approximately symmetric, bell-shaped distribution centered around the median of 15 leaves (range: 2 to 30).

---

## Technologies Used

- **Python 3**
- **pandas** — Excel ingestion, grouping, and data cleaning
- **numpy** — numerical column selection and calculations
- **matplotlib** — figure sizing, titles, axis labels, and layout control
- **seaborn** — statistical visualizations (`stripplot`, `barplot`, `boxplot`, `histplot`)
- **openpyxl** — `.xlsx` Excel file reader backend for `pandas`

---

## Installation & Local Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/Pratimds/Python-Data-Visualization-Project.git
   cd Python-Data-Visualization-Project
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter Notebook or JupyterLab and open [`Employee_Salary_Performance_Study.ipynb`](./Employee_Salary_Performance_Study.ipynb):
   ```bash
   jupyter notebook Employee_Salary_Performance_Study.ipynb
   ```

---

## Running in Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and select **File → Open notebook → GitHub**, or open the original notebook directly:  
   [Open in Google Colab](https://colab.research.google.com/drive/1bOGLDVPn1uY2rdH85R2V_gs0-JK18O0S?usp=sharing)
2. Upload [`Pratim_Das.xlsx`](./Pratim_Das.xlsx) to the Colab session storage (`/content/Pratim_Das.xlsx`) using the **Files** sidebar on the left.
3. Click **Runtime → Run all** to execute all cells and reproduce the cleaned dataset checks and all four charts.

---

## Repository Contents

- [`Employee_Salary_Performance_Study.ipynb`](https://github.com/Pratimds/Python-Data-Visualization-Project/blob/main/Employee_Salary_Performance_Study.ipynb) — Complete executed Jupyter/Colab notebook with all outputs and visualizations
- [`Pratim_Das.xlsx`](./Pratim_Das.xlsx) — Original Excel dataset
- [`README.md`](https://github.com/Pratimds/Python-Data-Visualization-Project/blob/main/README.md) — Project documentation
- [`requirements.txt`](./requirements.txt) — Python package dependencies
- [`.gitignore`](./.gitignore) — Excluded temporary, cache, and credential files
