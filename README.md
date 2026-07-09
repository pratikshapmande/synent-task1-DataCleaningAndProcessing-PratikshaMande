# Task 1: Data Cleaning & Preprocessing

## Problem Statement
The objective of this task is to clean and preprocess the Titanic dataset by handling missing values, removing unnecessary columns, eliminating duplicate records, and preparing the data for further analysis.

## Dataset Details
Dataset: Titanic Dataset

Features:
- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

Source: Kaggle Titanic Dataset

## Approach
1. Loaded the dataset using Pandas.
2. Identified missing values.
3. Filled missing values in:
   - Age using median value.
   - Embarked using mode value.
4. Removed the Cabin column due to a large number of missing values.
5. Checked and removed duplicate records.
6. Renamed columns for better readability.
7. Saved the cleaned dataset as Titanic_Cleaned.csv.

## Results
- Missing values successfully handled.
- Unnecessary column removed.
- Duplicate records removed.
- Dataset cleaned and prepared for analysis.
- Generated a cleaned dataset file: Titanic_Cleaned.csv.

## Tools Used
- Python
- Pandas
- Jupyter Notebook
- VS Code