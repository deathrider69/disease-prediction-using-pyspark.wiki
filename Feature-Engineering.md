# Feature Engineering

## Overview
Feature engineering involved creating a feature vector using PySpark's `VectorAssembler` to streamline input preparation for machine learning models.

## Steps
1. Aggregated relevant features into a single column using `VectorAssembler`.
2. Transformed the target variable `Disease` into an integer index using `StringIndexer`.

This process helped ensure the data was optimized for machine learning models.