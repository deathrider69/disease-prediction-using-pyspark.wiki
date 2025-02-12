# Data Preprocessing

## Handling Missing Values
- Missing values in the `Age` column were filled with the column's average.
- Other missing values were either removed or imputed based on data distribution.

## Removing Duplicates
- Duplicate rows were identified and removed to ensure data quality.

## Data Transformation
- Numerical features were standardized for consistency.
- The categorical target variable `Disease` was indexed using PySpark's `StringIndexer` for machine learning purposes.