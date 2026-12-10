# Task 3 – Data Cleaning and Preprocessing

**Oasis Infobyte | Data Analytics Internship**

## Project Overview

This project focuses on cleaning and preprocessing the Ames Housing Dataset using Python, Pandas, and NumPy. The objective is to transform a dataset containing missing values and potential data quality issues into a clean, consistent, and analysis-ready dataset.

The project demonstrates practical data cleaning techniques, including missing value treatment, duplicate detection, standardisation, outlier assessment, and data type correction.

## Objectives

- Assess the quality of the original dataset.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Standardise categorical data.
- Detect numerical outliers using the IQR method.
- Correct inappropriate data types.
- Compare data quality before and after cleaning.
- Export the cleaned dataset into CSV format.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Jupyter Notebook | Development and documentation |

## Dataset Information

- **Dataset:** Ames Housing Dataset
- **Original File:** `train.txt`
- **Total Records:** 1,460
- **Total Columns:** 81
- **Data Type:** Numerical and categorical

The dataset contains residential property information, including house characteristics, quality ratings, garage details, basement features, and sale prices.

## Data Cleaning Workflow

### 1. Data Quality Assessment
- Inspected dataset dimensions, column names, and data types.
- Identified missing values in individual columns.
- Checked duplicate records.
- Examined numerical distributions using descriptive statistics.

### 2. Missing Value Treatment
Different strategies were selected based on the meaning and distribution of each column.

- **Median Imputation:** Applied to `LotFrontage`, `MasVnrArea`, and `GarageYrBlt`.
- **Categorical Replacement:** Used `"None"` for columns where missing values represent the absence of a property feature.
- **Mode Imputation:** Used the most frequent value (`SBrkr`) for the `Electrical` column.
- **MasVnrType:** Investigated its relationship with `MasVnrArea`. Missing values were classified as `"None"` for zero veneer area and `"Unknown"` where the information was unavailable or incomplete.

### 3. Duplicate Removal
- Identified duplicate rows using Pandas.
- Applied `drop_duplicates()` to remove duplicates.
- No duplicate records were found in the original dataset.

### 4. Data Standardisation
- Removed unnecessary leading and trailing spaces from categorical values.
- Checked unique categorical values for consistency.
- Preserved the original category labels.

### 5. Outlier Detection and Handling
- Used the **Interquartile Range (IQR)** method to identify potential outliers in numerical columns.
- Examined extreme values in columns such as `SalePrice`, `LotArea`, and `GrLivArea`.
- Retained potentially genuine extreme observations instead of automatically removing or capping them.

### 6. Data Type Correction
- Converted `Id` to string because it represents an identifier.
- Converted `MSSubClass` to string because it represents a classification code.
- Converted `SalePrice` to `float64` for monetary analysis.

### 7. Before vs. After Comparison
Created a data quality comparison report to evaluate improvements achieved during preprocessing.

## Results

| Quality Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 1,460 | 1,460 |
| Total Columns | 81 | 81 |
| Missing Values | 7,829 | 0 |
| Duplicate Rows | 0 | 0 |
| Numerical Columns | 38 | 36 |
| Categorical Columns | 43 | 45 |

**Data Type Corrections:** 3 columns (`Id`, `MSSubClass`, and `SalePrice`) had their data types corrected.

**Final Outcome:** The cleaned dataset contains 1,460 records and 81 columns, with no missing values or duplicate rows.

## Project Structure

```text
DataAnalytics-Task3-CleaningData/
│
├── README.md
├── RahulJaiswal_Task3.ipynb
├── train.txt
│
└── output/
    ├── Housing_Cleaned.csv
    └── Before_After_Quality_Report.csv
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/15rahul10/OIBSIP.git
```

2. Navigate to the project directory:

```bash
cd OIBSIP/DataAnalytics-Task3-CleaningData
```

3. Install the required libraries:

```bash
pip install pandas numpy jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `RahulJaiswal_Task3.ipynb` and run the notebook cells sequentially.

The notebook reads `train.txt` and generates the cleaned dataset and quality report inside the `output/` directory.

## Project Deliverables

- Jupyter Notebook containing the complete data cleaning workflow.
- Original dataset (`train.txt`).
- Cleaned dataset (`Housing_Cleaned.csv`).
- Before-and-after quality report (`Before_After_Quality_Report.csv`).

## Key Learnings

- Handling missing values using appropriate imputation strategies.
- Detecting and evaluating outliers using IQR.
- Identifying and removing duplicate records.
- Standardising categorical data.
- Correcting data types using Pandas.
- Generating data quality reports.
- Preparing datasets for further analysis.

## Author

**Rahul Jaiswal**  
Data Analytics Intern  
Oasis Infobyte

**GitHub Repository:**  
https://github.com/15rahul10/OIBSIP

---

