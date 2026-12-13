# Financial Transaction Fraud Analysis

## Project Overview
This project focuses on analyzing financial transactions to identify patterns and characteristics associated with fraudulent transactions. Using Python and data analysis techniques, the dataset is examined, cleaned, visualized, and transformed through feature engineering to better understand fraudulent financial activities.

## Objectives
- Understand and explore the financial transaction dataset.
- Assess data quality and handle data cleaning where necessary.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns and relationships between transaction attributes and fraud.
- Create meaningful features to improve the dataset for further analysis.

## Dataset
The dataset contains simulated financial transactions with information about transaction types, amounts, account balances, and fraud labels.

### Important Attributes
- `step` – Represents the time step of the transaction.
- `type` – Type of financial transaction.
- `amount` – Amount transferred in the transaction.
- `nameOrig` – Identifier of the originating account.
- `oldbalanceOrg` – Balance of the originating account before the transaction.
- `newbalanceOrig` – Balance of the originating account after the transaction.
- `nameDest` – Identifier of the destination account.
- `oldbalanceDest` – Balance of the destination account before the transaction.
- `newbalanceDest` – Balance of the destination account after the transaction.
- `isFraud` – Indicates whether the transaction is fraudulent.

## Methodology

### Task 1: Dataset Selection and Understanding
- Loaded the dataset using Pandas.
- Examined dataset dimensions, columns, data types and sample records.
- Reviewed the purpose and meaning of the attributes.

### Task 2: Data Quality Assessment and Cleaning
- Checked for missing values and duplicate records.
- Examined data types and categorical values.
- Assessed invalid records and potential outliers.
- Applied cleaning steps where necessary.

### Task 3: Exploratory Data Analysis (EDA)
- Performed descriptive statistical analysis.
- Analyzed numerical and categorical variables.
- Examined relationships between transaction attributes and fraud.
- Used visualizations such as histograms, count plots, box plots, scatter plots and correlation heatmaps.
- Identified patterns and anomalies in financial transactions.

### Task 4: Feature Engineering
Created additional features from existing dataset attributes to better understand transaction behavior, including balance differences, logarithmic transaction amounts, balance ratios and other derived features.

### Task 5: Final Analysis and Documentation
- Summarized EDA findings.
- Documented engineered features.
- Reviewed dataset changes and limitations.
- Exported the processed dataset.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Findings
The analysis explores fraudulent transaction patterns, transaction type distributions, transaction amounts, account balance changes and relationships between financial attributes. The findings help identify characteristics that may distinguish fraudulent from legitimate transactions.

## Project Files
- `eda_feature_engineering.ipynb` - Notebook containing the complete analysis.
- `raw_data.csv` - Original dataset used for the project (hosted on Google Drive due to file size).
- `fraud_detection_cleaned.csv` - Processed dataset containing cleaned data and engineered features (hosted on Google Drive due to file size).
- `README.md` - Project documentation.
- **Dataset Download (Google Drive):** https://drive.google.com/drive/folders/1QBn28GKcjB48mTihWdCZj66EnXtOCoWB?usp=sharing
-

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_USN_SECTION.git
   ```
2. Navigate to the project folder.
3. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
4. Open the Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `fraud_analysis.ipynb` and run the cells sequentially.

## Conclusion
This project provides an exploratory analysis of financial transaction data to understand fraudulent activity, assess data quality, and derive meaningful features. The analysis and feature engineering provide a foundation for further investigation into financial fraud detection.

## Author
Individual Academic Assignment
