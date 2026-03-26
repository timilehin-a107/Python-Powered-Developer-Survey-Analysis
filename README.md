# Python-Powered-Developer-Survey-Analysis
In this project I used Python  to clean and analyse Stack Overflow survey data and built interactive Cognos dashboards  showing trends in technical skills and industry insights.

import pandas as pd
import numpy as np

# Load dataset
df = pd.read_csv('2018_Financial_Data.csv')
# Show first 5 rows
df.head()

#Changing first column name from 'Unnamed' to 'Stock Name'
df.rename(columns={df.columns[0]: "Stock Name"}, inplace=True)
df.head()

# Dataset info
df.info()

# Statistics for numeric columns
df.describe()

# Check for missing values
print("Missing values per column:")
print(df.isnull().sum())

# Drop columns where the number of non-NaN values is more than 50%
# This allows us to get rid of columns that will not contribute meaningfully to the dataset
threshold = len(df) * 0.5
df = df.dropna(axis=1, thresh= threshold)

df.describe()

# Impute missing values with median for each numeric column
numeric_cols = df.select_dtypes(include=[np.number]).columns

for col in numeric_cols:
    median_value = df[col].median()
    df[col].fillna(median_value, inplace=True)
# Inputting "missing" to replace categorical columns which do not have values
category_cols = [df.columns.get_loc(col) for col in df.select_dtypes(include=['object']).columns]

for col_idx in category_cols:
    df.iloc[:, col_idx] = df.iloc[:, col_idx].fillna('Missing')
# Check again for missing values
print("Missing values per column:")
print(df.isnull().sum())

#Save cleaned dataset for future use
df.to_csv('2018_Financial_Data_Cleaned.csv', index=False)
