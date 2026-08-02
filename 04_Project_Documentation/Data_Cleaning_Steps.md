# Data Cleaning Steps

## Data Source

- Dataset: Customer Churn Dataset (CSV)
- Total Rows (Original): 7,044
- Total Columns: 21

## Data Cleaning Process

The following data cleaning steps were performed using Power Query in Power BI:

### 1. Imported Dataset
- Imported the Customer Churn CSV dataset into Power BI.

### 2. Checked Data Types
- Verified the data type of each column.
- Changed the **Total Charges** column to **Decimal Number**.

### 3. Checked Null / Blank Values
- Identified blank values in the **Total Charges** column.
- Around 11 blank records (approximately 1%) were found.

### 4. Handled Blank Values
- Removed rows containing blank values in the **Total Charges** column.

### 5. Checked Duplicate Records
- Verified duplicate Customer IDs.
- No duplicate records were found.

### 6. Checked Errors
- Verified all columns for errors.
- No data errors were found.

## Final Clean Dataset

- Total Rows: 7,043
- Total Columns: 21

The cleaned dataset was loaded into Power BI for further analysis and dashboard development.