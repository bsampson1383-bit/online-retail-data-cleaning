# Online Retail Data Cleaning Project

## Project Overview
This project focuses on cleaning and preparing an online retail transaction dataset for further analysis. The goal was to identify data quality issues, investigate unusual values, and create a more reliable dataset for exploratory data analysis and reporting.

## Dataset
**Source:** UCI Machine Learning Repository – Online Retail Dataset

The dataset contains transactions from a UK-based online retailer.

**Original dataset size:**
- 541,909 rows
- 8 columns

## Tools Used
- Python
- Pandas
- NumPy
- Kaggle Notebook

## Data Cleaning Process
The following steps were completed:

1. Inspected the dataset structure and dimensions.
2. Assessed missing values.
3. Investigated negative quantities and unit prices.
4. Reviewed missing product descriptions.
5. Investigated missing customer IDs.
6. Checked and reviewed data types.
7. Standardized text formatting in Description and Country.
8. Identified and removed exact duplicate records.
9. Validated the cleaned dataset.

## Key Findings
- 5,268 exact duplicate records were removed.
- Missing Description values were investigated and retained.
- Missing CustomerID values were investigated and retained.
- Negative quantities were preserved because they may represent returns or cancellations.
- Negative unit prices were investigated as accounting adjustments.
- CustomerID was converted to a nullable integer data type.
- InvoiceDate was confirmed as a datetime data type.

## Final Dataset
- **Rows:** 536,641
- **Columns:** 8
- **Remaining exact duplicates:** 0

Missing values were intentionally retained where appropriate to preserve potentially useful transaction information.

## Project Files
- `online_retail_cleaned.csv` – Cleaned dataset.
- `online_retail_data_cleaning.ipynb` – Notebook containing the data cleaning process.

## Conclusion
The dataset was cleaned, reviewed, and validated for future exploratory data analysis and reporting. This project demonstrates foundational data analytics skills, including data profiling, data quality assessment, data cleaning, and validation.

## Dataset Citation
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33