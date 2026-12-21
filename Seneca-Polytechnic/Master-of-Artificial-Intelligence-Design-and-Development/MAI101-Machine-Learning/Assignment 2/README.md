# MAI101 - Assignment 2: Used Vehicle Sales Classification

**Seneca Polytechnic | Fall 2026**

## Assignment Overview

Develop classification models to predict whether a used vehicle will sell on schedule for an Ontario vehicle dealership, using the dataset from Assignment 1.

## Target Variable: ON_SCHEDULE

Create a binary target variable using `SELLING_PRICE`, `BODY_TYPE`, and `LISTING_DAYS`.

The calculation uses three concepts:

- **Target days:** The nominal selling period assigned to each vehicle body type (e.g., SUV = 50 days).
- **Allowed days:** The maximum permitted selling period, calculated as `(target_days × 2) + 2`. For an SUV, this is 102 days.
- **Listing days:** The actual number of days the vehicle remained listed for sale, from the time it was listed until it was sold or the listing ended.

**Classification rules:**

- `ON_SCHEDULE = 1`: The vehicle was sold (selling price is available) and actual listing days are within the allowed period.
- `ON_SCHEDULE = 0`: The vehicle was not sold (selling price is missing) or actual listing days exceed the allowed period.

**Predictor restrictions:** Exclude `SELLING_PRICE`, `LISTING_DAYS`, and the intermediate `TARGET_DAYS` calculation from model predictors. `BODY_TYPE` may be used because it is known when the vehicle is prepared for sale.

## Assignment Requirements

1. **Exploratory Data Analysis:** Examine the dataset and the distribution of the new target variable.
2. **Data Preparation:** Prepare features, handle relevant data issues, and prevent data leakage.
3. **Model Development:** Build at least three classification models using algorithms covered in class.
4. **Model Evaluation:** Compare model performance using appropriate classification metrics.
5. **Model Selection:** Identify the best model and discuss its performance and limitations.

## Submission Requirements

- Jupyter Notebook (`.ipynb`) with integrated explanations, code, and outputs.
- PDF version of the notebook.

## Skills Demonstrated

Target-variable engineering, data preparation, classification, supervised machine learning, model evaluation, and model selection.
