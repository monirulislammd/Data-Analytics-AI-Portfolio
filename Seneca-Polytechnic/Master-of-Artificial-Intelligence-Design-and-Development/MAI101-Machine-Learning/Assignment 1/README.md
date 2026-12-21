# MAI101 - Assignment 1: Used Vehicle Price Prediction

**Course:** MAI101 - Machine Learning  
**Institution:** Seneca Polytechnic  
**Semester:** Fall 2026

## Assignment Overview

The assignment involves developing a linear regression model to predict the selling price of used vehicles for a small vehicle dealership in Ontario.

The analysis uses historical vehicle listing and sales data. The objective is to determine whether vehicle information available when preparing a vehicle for sale can be used to estimate its eventual selling price.

## Dataset

The dataset contains vehicle information, including:

- Vehicle make, model, and year
- Kilometres driven and engine size
- Fuel type, transmission, and body type
- Drivetrain, doors, and seats
- Accident history and previous owners
- Colour, warranty, and vehicle condition
- Listing days and selling price

**Target variable:** `SELLING_PRICE`

**Important:** `LISTING_DAYS` must be excluded from the predictors because it is not known when the vehicle is prepared for sale.

## Assignment Requirements

### 1. Exploratory Data Analysis (EDA)
- Examine dataset size, structure, and variable types.
- Identify missing values and potential outliers.
- Explore numerical distributions and relationships between predictors and selling price.
- Examine relevant categorical variables.

### 2. Data Preparation
- Identify and address issues with individual variables.
- Handle missing or invalid values, data types, and categorical variables.
- Separate predictors from the target variable.
- Split data into training and testing sets.
- Apply preprocessing without allowing test data to influence training.

### 3. Model Development
- Build a linear regression model.
- Show the code, model development process, and relevant output.

### 4. Model Evaluation
- Apply appropriate performance measures.
- Assess prediction accuracy using evaluation results and visualizations.
- Reflect on model strengths and limitations.
- Optionally, develop an improved linear regression model and compare its performance.

## Submission Requirements

- One Jupyter Notebook (`.ipynb`) containing integrated explanations, code, and outputs.
- One PDF version of the notebook containing the report, code, and outputs.

## Skills Demonstrated

Exploratory data analysis, data cleaning, feature preparation, linear regression, model evaluation, data visualization, and predictive analytics.
