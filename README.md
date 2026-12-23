# AI/ML Internship – Cynaris Solutions

## Overview

This repository documents my daily learning, hands-on practical tasks,
and progress during my AI/ML internship at Cynaris Solutions.

The objective of this internship is to develop practical skills in
Artificial Intelligence, Machine Learning, data analysis, data
preprocessing, and professional software development workflows.

## Technologies Used

- Python
- NumPy
- Pandas
- PyArrow
- VS Code
- Python Notebooks (.ipynb)
- Git and GitHub
- Python Virtual Environment

## Week 1 – AI/ML Fundamentals

### Day 1 – NumPy Fundamentals

**Status:** Completed

#### Topics Covered

- Introduction to NumPy
- Creation of 1D, 2D and 3D arrays
- Array dimensions and shapes
- Array indexing and slicing
- Broadcasting
- Vectorised operations
- Matrix multiplication
- Statistical operations

#### Practical Tasks

- Created multidimensional NumPy arrays.
- Verified array dimensions and shapes.
- Performed arithmetic operations without Python loops.
- Implemented broadcasting and matrix multiplication.
- Loaded the Iris dataset.
- Calculated mean, standard deviation and correlation.

#### Learning Outcome

Developed an understanding of numerical computing, multidimensional
arrays and efficient mathematical operations using NumPy.

---

### Day 2 – Pandas for Data Manipulation

**Status:** Completed

#### Topics Covered

- Pandas DataFrames
- CSV data loading
- Dataset exploration
- Filtering
- GroupBy and aggregation
- Merge operations
- Pivot tables
- Data cleaning
- CSV and Parquet file formats

#### Practical Tasks

- Loaded a real Indian Census dataset.
- Inspected dataset shape, data types and first 10 records.
- Performed filtering, groupby, merge and pivot table operations.
- Checked missing values and duplicate records.
- Standardised column names and text values.
- Exported the cleaned dataset to CSV and Parquet.
- Compared file sizes and calculated storage reduction.

#### Learning Outcome

Developed practical skills in data exploration, manipulation,
cleaning and efficient data storage using Pandas.

---

### Day 3 – Data Loading, Cleaning & Inspection

**Status:** Practical work completed

#### Dataset

- Dataset: Customer_Churn_200.csv
- Initial dataset: 200 rows and 15 columns
- Processed dataset: 198 rows and 16 columns

#### Topics Covered

- Dataset loading and inspection
- Descriptive statistics
- Missing value detection
- Duplicate record removal
- Mean and mode imputation
- Categorical data standardisation
- Data type conversion
- Date feature extraction
- Feature removal
- Outlier detection using IQR
- Outlier treatment
- Correlation analysis
- Data quality validation

#### Practical Tasks

##### 1. Data Loading and Inspection

- Loaded the customer churn dataset using Pandas.
- Created a copy to preserve the original dataset.
- Inspected the dataset using head(), tail(), info(),
  describe() and dtypes.
- Analysed categorical values using unique() and value_counts().
- Examined numerical features using descriptive statistics.

##### 2. Duplicate Handling

- Identified 2 duplicate records.
- Removed duplicate rows using drop_duplicates().
- Reduced the dataset from 200 to 198 records.

##### 3. Missing Value Handling

Identified 30 missing values across five columns.

| Feature | Missing Values | Imputation Method |
|---------|---------------:|-------------------|
| Age | 5 | Mean |
| City | 8 | Mode |
| Monthly_Charges | 4 | Mode |
| Payment_Method | 8 | Mode |
| Satisfaction_Score | 5 | Mean |
| Total | 30 | |

Successfully handled all identified missing values using fillna().

##### 4. Categorical Data Standardisation

- Removed unnecessary whitespace from categorical values.
- Standardised Bangalore and bangalore to Bengaluru.
- Standardised male to Male.
- Standardised upi to UPI.
- Standardised basic to Basic.
- Verified categorical consistency using value_counts().

##### 5. Feature Engineering and Data Type Conversion

- Removed the Customer_ID column.
- Extracted date components from Signup_Date:
  - Signup_Day
  - Signup_Month
  - Signup_Year
- Converted extracted date features into integer data types.
- Removed the original Signup_Date column.
- Converted Age, Monthly_Charges and Satisfaction_Score
  into integer data types.

##### 6. Outlier Detection Using IQR

Calculated the first quartile (Q1), third quartile (Q3),
Interquartile Range (IQR), lower bound and upper bound.

Formula:

    IQR = Q3 - Q1
    Lower Bound = Q1 - 1.5 * IQR
    Upper Bound = Q3 + 1.5 * IQR

Applied outlier detection to the following numerical features:

- Age
- Monthly_Charges
- Tenure_Months
- Support_Tickets
- Last_Login_Days
- Monthly_Usage_Hours
- Satisfaction_Score

##### 7. Outlier Treatment

Identified the following extreme values:

| Feature | Extreme Value | Treatment |
|---------|--------------:|-----------|
| Age | 150 | Mean replacement |
| Monthly_Charges | 50000 | Mean replacement |
| Monthly_Usage_Hours | 1000 | Mean replacement |

- Replaced age values greater than 100.
- Replaced monthly charges greater than 3000.
- Replaced monthly usage hours greater than 200.
- Repeated IQR analysis after outlier treatment.
- Observed zero remaining IQR outliers across the seven
  selected numerical features.

##### 8. Correlation Analysis

- Generated a correlation matrix using corr(numeric_only=True).
- Examined relationships between numerical features.
- Explored correlations with the customer churn target variable.

##### 9. Data Quality Inspection

- Inspected the processed dataset using info().
- Verified that all 198 records contained non-null values.
- Inspected the first and last records.
- Rechecked numerical features after outlier treatment.

#### Data Cleaning Results

| Metric | Before Cleaning | After Cleaning |
|--------|----------------:|---------------:|
| Total Records | 200 | 198 |
| Total Columns | 15 | 16 |
| Missing Values | 30 | 0 |
| Duplicate Records | 2 | Removed |
| Detected IQR Outliers | 3 | 0 |

#### Learning Outcome

Developed practical skills in preparing datasets for machine
learning through data inspection, missing value imputation,
duplicate removal, categorical standardisation, feature engineering,
data type conversion, statistical outlier treatment and
correlation analysis.

#### Future Improvements

- Add automated assertion-based data quality tests.
- Assign the reset_index() result back to the DataFrame.
- Use relative dataset paths for repository portability.
- Evaluate median-based outlier replacement.
- Calculate replacement statistics without extreme values.
- Add detailed comments explaining each cleaning decision.

---

## Git Workflow

- Main branch: main
- Weekly feature branch: feat/aiml-W1-poorna
- Minimum two descriptive practical commits per day.
- Push completed practical tasks to GitHub.
- Raise Pull Requests for code review.
- Maintain daily learning documentation.

## Internship Progress

| Week | Day | Topic | Status |
|------|-----|-------|--------|
| 1 | 1 | NumPy Fundamentals | Completed |
| 1 | 2 | Pandas for Data Manipulation | Completed |
| 1 | 3 | Data Loading, Cleaning & Inspection | Practical work completed |
| 1 | 4 | Upcoming | Pending |
| 1 | 5 | Upcoming | Pending |

## Author

**Poorna Dinesh H D**

AI/ML Intern – Cynaris Solutions

## Note

This repository will be continuously updated with daily learning,
practical implementations, datasets and internship progress.