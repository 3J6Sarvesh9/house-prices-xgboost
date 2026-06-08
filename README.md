# House Prices Prediction using XGBoost

## Project Overview

This project is my solution to the Kaggle House Prices competition.

The objective is to predict house sale prices using property features such as lot size, neighborhood, garage information, basement details, and many other attributes.

The project focuses on:

* Data preprocessing
* Missing value handling
* Feature engineering
* Categorical encoding
* XGBoost regression

## Dataset

Competition:
House Prices - Advanced Regression Techniques

Files used:

* train.csv
* test.csv

## Preprocessing Steps

### Missing Value Handling

Several missing values have meaningful interpretations and were replaced with custom categories:

* NoGarage
* NoBasement
* NoPool
* NoFence
* NoFireplace
* NoAlleyAccess

Numerical missing values were filled using median values.

Categorical missing values were filled using mode values where appropriate.

### Feature Engineering

* Removed the Id column
* Binary categorical features encoded using LabelEncoder
* Multi-category features encoded using One-Hot Encoding

## Model

XGBoost Regressor

Parameters:

* n_estimators = 800
* learning_rate = 0.1
* max_depth = 3
* random_state = 42

## Results

Cross Validation R² Score: approximately 0.89

Kaggle Public Score: approximately 0.135

## Skills Demonstrated

* Data Cleaning
* Feature Engineering
* Missing Value Analysis
* Categorical Encoding
* XGBoost
* Model Evaluation
* Kaggle Workflow

## Future Improvements

* Pipeline-based preprocessing
* ColumnTransformer
* Hyperparameter optimization
* Target variable log transformation

## Author

Sarvesh Zade
