README – Electricity Consumption Analysis
Project Overview

This project analyzes and models building-level electricity consumption using a dataset containing structural, environmental, and occupancy details of various buildings. The Python script (converted from a Jupyter notebook) performs data loading, preprocessing, exploratory data analysis, feature engineering, and model training to predict monthly electricity bills.

What the Python Script Does

Loads the dataset (Electricity BILL.csv).

Cleans and preprocesses the data (handling missing values, encoding categorical columns, scaling numerical values).

Performs exploratory analysis to understand variable distributions and correlations.

Trains machine-learning models for predicting electricity bills.

Evaluates model performance and generates predictions.

Dataset Description – Electricity BILL.csv

Number of records: 1250
Target Variable: Electricity_Bill (monthly bill amount)

Columns

Building_Type: Category of building (Residential, Commercial, Industrial, Institutional).

Construction_Year: Year when the building was constructed.

Number_of_Floors: Total floors in the building.

Energy_Consumption_Per_SqM: Energy usage per square meter.

Water_Usage_Per_Building: Total monthly water usage.

Waste_Recycled_Percentage: Percentage of waste recycled.

Occupancy_Rate: Percentage of occupied units.

Indoor_Air_Quality: Indoor air quality index.

Number_of_Residents: Total residents or users in the building.

Electricity_Bill: Monthly electricity cost (target variable).
