# MAI101 - Assignment 3: Fraud Detection Using Machine Learning

**Seneca Polytechnic | Fall 2026**

## Assignment Overview

Develop binary classification models to detect fraudulent banking transactions for a large banking organization. The objective is to predict whether a transaction is fraudulent using the target variable `is_fraud`.

## Dataset Description

The dataset contains banking transaction records with 28 columns: 27 potential predictor variables and one target variable, `is_fraud`.

The variables cover several aspects of transactions and customer activity:

- **Transaction details:** Transaction amount, transaction hour, day of the week, weekend status, and transaction channel.
- **Customer information:** Age, gender, country, credit score, credit limit, and number of cards held.
- **Transaction security:** Card-present status, chip and PIN usage, PIN retries, and POS entry fallback.
- **Location and risk indicators:** Distance from home, distance from the previous transaction, international transactions, and high-risk countries.
- **Spending behaviour:** Average and standard deviation of transaction amounts over the previous 30 days.
- **Merchant and device information:** Merchant category and country, device type, browser, and email domain.

**Target variable:** `is_fraud` — indicates whether a transaction is fraudulent.

## Assignment Requirements

### 1. Exploratory Data Analysis (EDA)
- Examine the dataset and identify important characteristics.
- Present two or three key findings supported by relevant output.

### 2. Data Preparation
- Identify issues with individual variables and explain the applied transformations.
- Address dataset-level preparation requirements, where necessary.
- Prepare the data appropriately for the classification algorithms.

### 3. Model Development

Build at least four classification models:

- At least two conventional classification algorithms covered in class, with appropriate hyperparameter tuning.
- Two Multi-Layer Perceptron (MLP) classifiers with different architectures.

### 4. Model Evaluation and Selection
- Evaluate models using appropriate classification performance measures.
- Compare their performance and select the best-performing model.
- Report the selected model's performance and discuss its strengths and limitations.

## Submission Requirements

- Jupyter Notebook (`.ipynb`) containing integrated explanations, code, and outputs.
- PDF version of the notebook.

## Skills Demonstrated

Exploratory data analysis, data preparation, fraud detection, binary classification, hyperparameter tuning, neural networks, MLP architecture design, model evaluation, and model selection.
