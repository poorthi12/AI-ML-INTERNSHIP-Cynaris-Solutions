# AI/ML Internship – Cynaris Solutions

## Overview

This repository documents my daily learning, practical implementations and progress during my AI/ML internship at Cynaris Solutions, focusing on data analysis, machine learning and professional development workflows.

## Technologies Used

- **Language:** Python
- **Libraries:** NumPy, Pandas, PyArrow, Matplotlib, Seaborn, Scikit-learn
- **Development Tools:** VS Code, Python Notebooks (.ipynb)
- **Version Control:** Git and GitHub
- **Environment:** Python Virtual Environment

## Week 1 – AI/ML Fundamentals

### Day 1 – NumPy Fundamentals

- Created and manipulated 1D, 2D and 3D arrays.
- Implemented indexing, slicing, broadcasting and vectorised operations.
- Performed matrix multiplication and statistical analysis.
- Calculated mean, standard deviation and correlation using the Iris dataset.

### Day 2 – Pandas for Data Manipulation

- Loaded and explored an Indian Census dataset.
- Implemented filtering, groupby, merge and pivot table operations.
- Performed data cleaning and standardisation.
- Exported datasets to CSV and Parquet formats and compared file sizes.

### Day 3 – Data Loading, Cleaning & Inspection

**Dataset:** Customer Churn

- Performed dataset inspection and descriptive analysis.
- Removed duplicate records and handled missing values.
- Standardised categorical values and converted data types.
- Implemented date feature extraction.
- Detected and treated outliers using statistical techniques.
- Performed correlation analysis and exported the cleaned dataset.

| Metric | Before | After |
|---|---:|---:|
| Records | 200 | 198 |
| Columns | 15 | 16 |
| Missing values | 30 | 0 |
| Duplicate records | 2 | 0 |

### Day 4 – Exploratory Data Analysis (EDA)

**Dataset:** Cleaned Customer Churn

- Performed numerical and categorical data analysis.
- Generated histograms, bar charts and correlation heatmaps.
- Examined relationships between customer features and churn.
- Documented key observations and an EDA narrative.

**Key Findings:**

- Average customer age was approximately 44 years.
- Mumbai had the highest customer count.
- Support tickets showed a weak positive correlation with churn (0.23).
- Customer satisfaction showed a weak negative correlation with churn (-0.22).

### Day 5 – Data Visualisation: Matplotlib & Seaborn

**Dataset:** SMS Spam Classification

- Removed unnecessary columns and duplicate records.
- Extracted character count, word count and estimated sentence count.
- Created Matplotlib bar charts, pie charts, histograms, scatter plots and subplots.
- Implemented Seaborn count plots, box plots, violin plots, KDE plots, pair plots and correlation heatmaps.
- Analysed class imbalance and message distribution patterns.
- Exported the cleaned dataset and documented visualisation findings.

**Dataset Summary:**

| Metric | Value |
|---|---:|
| Original records | 5,572 |
| Duplicate records removed | 403 |
| Cleaned records | 5,169 |
| Ham messages | 4,516 |
| Spam messages | 653 |

**Key Findings:**

- Ham messages represent 87.37% of the cleaned dataset.
- Spam messages represent 12.63% of the cleaned dataset.
- Spam messages contain approximately 138 characters on average, compared to 71 characters in ham messages.
- Message length and word count could be useful features for spam classification.

## Week 2 – Machine Learning Fundamentals

### Day 1 – Feature Engineering & Encoding

**Dataset:** Cleaned Customer Churn

- Implemented LabelEncoder, OneHotEncoder and OrdinalEncoder.
- Compared categorical encoding techniques and their trade-offs.
- Applied StandardScaler, MinMaxScaler and RobustScaler.
- Visualised feature distributions before and after scaling.
- Implemented SelectKBest using ANOVA F-scores to identify the top five features.
- Analysed the relevance of selected features to customer churn.

**Feature Selection Summary:**

| Metric | Before | After |
|---|---:|---:|
| Records | 198 | 198 |
| Input features | 26 | 5 |
| Total columns | 27 | 6 |

**Key Findings:**

- Scaling changed feature ranges while preserving distribution shapes.
- Support tickets and customer satisfaction achieved the highest feature selection scores.
- Feature selection reduced dimensionality by 80.77% while retaining all customer records.

### Day 2 – Feature Scaling & Selection

**Dataset:** Penguins

- Performed dataset inspection and missing value imputation.
- Implemented LabelEncoder, OneHotEncoder and OrdinalEncoder.
- Compared categorical encoding techniques and their trade-offs.
- Applied StandardScaler, MinMaxScaler and RobustScaler.
- Visualised feature distributions before and after scaling.
- Implemented SelectKBest and documented the relevance of the top five features.
- Exported cleaned, encoded and selected feature datasets.

**Feature Selection Summary:**

| Metric | Before | After |
|---|---:|---:|
| Records | 344 | 344 |
| Input features | 9 | 5 |
| Total columns | 10 | 6 |

**Key Findings:**

- Median and mode imputation handled numerical and categorical missing values.
- Scaling changed feature ranges while preserving distribution shapes.
- SelectKBest identified the five highest-scoring features for penguin species classification.
- Feature selection reduced dimensionality by 44.44% while retaining all records.

### Day 3 – Handling Imbalanced Data — SMOTE

**Dataset:** SMS Spam

- Analysed class imbalance using count plots and pie charts.
- Implemented stratified train-test splitting and feature scaling.
- Applied Random Oversampling, Random Undersampling and SMOTE.
- Compared class distributions before and after resampling.
- Trained Logistic Regression models before and after SMOTE.
- Compared model performance using evaluation metrics and confusion matrices.
- Validated and exported balanced datasets and evaluation results.

**Key Findings:**

- The original dataset contained a significant class imbalance.
- SMOTE balanced the training dataset by generating synthetic minority class samples.
- Resampling was applied only to training data to prevent data leakage.
- Accuracy alone is insufficient for evaluating imbalanced datasets.

### Day 4 – Train/Test Split & Cross-Validation

**Dataset:** Breast Cancer Wisconsin

- Implemented 70:30, 80:20 and 90:10 train-test splitting.
- Compared random and stratified splitting techniques.
- Implemented KFold and StratifiedKFold cross-validation.
- Compared 3-fold, 5-fold and 10-fold cross-validation.
- Built a StandardScaler and Logistic Regression pipeline.
- Compared training, validation and testing performance.
- Evaluated the final model using classification metrics, confusion matrix and ROC-AUC.
- Implemented validation tests and exported evaluation results.

**Dataset Summary:**

| Metric | Value |
|---|---:|
| Total Records | 569 |
| Input Features | 30 |
| Training Records | 455 |
| Testing Records | 114 |
| Selected Split | 80:20 |
| Cross-Validation | 5-Fold StratifiedKFold |

**Key Findings:**

- Stratified splitting approximately preserved class proportions.
- Cross-validation provided multiple estimates of model performance.
- Pipeline-based scaling prevented preprocessing data leakage.
- The independent testing dataset was reserved for final model evaluation.


### Day 5 – End-to-End Preprocessing Pipeline

**Dataset:** Titanic

- Performed EDA, missing value analysis and feature engineering.
- Implemented stratified train-test splitting.
- Applied SimpleImputer, OneHotEncoder and StandardScaler.
- Built an automated preprocessing pipeline using ColumnTransformer and Pipeline.
- Implemented SelectKBest and exported ML-ready datasets.
- Compared Logistic Regression with and without SMOTE.
- Applied five-fold cross-validation and evaluated model performance.
- Saved the reusable pipeline using Joblib and implemented validation tests.

**Dataset Summary:**

| Metric | Value |
|---|---:|
| Total Records | 891 |
| Original Columns | 15 |
| Training Records | 712 |
| Testing Records | 179 |
| Preprocessed Features | 10 |
| Selected Features | 5 |
| Feature Reduction | 50% |

**Key Findings:**

- Automated preprocessing reduced repetitive manual operations.
- Training-only preprocessing prevented data leakage.
- Feature selection reduced the number of preprocessed features by 50%.
- The saved pipeline supports predictions on new passenger data.

## Internship Progress

| Week | Day | Topic | Status |
|---|---|---|---|
| 1 | 1 | NumPy Fundamentals | Completed |
| 1 | 2 | Pandas Data Manipulation | Completed |
| 1 | 3 | Data Loading and Cleaning | Completed |
| 1 | 4 | Exploratory Data Analysis | Completed |
| 1 | 5 | Data Visualisation | Completed |
| 2 | 1 | Feature Engineering & Encoding | Practical work completed |
| 2 | 2 | Feature Scaling & Selection | Completed |
| 2 | 3 | Handling Imbalanced Data — SMOTE | Completed |
| 2 | 4 | Train/Test Split & Cross-Validation | Completed |
| 2 | 5 | End-to-End Preprocessing Pipeline | Completed |

## Dependency Installation

Install the required Python libraries:

```bash
pip install -r requirements-week01.txt
pip install -r requirements-week02.txt
```

## Git Workflow

- Main branch: `main`
- Week 1 feature branch: `feat/aiml-W1-poorna`
- Week 2 feature branch: `feat/aiml-W2-poorna`
- Minimum two descriptive commits per day.
- Push practical implementations and raise pull requests.
- Maintain daily learning documentation.

## Author

**Poorna Dinesh H D**

AI/ML Intern – Cynaris Solutions