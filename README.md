# Airline Passenger Satisfaction Prediction

## Overview

This project focuses on predicting airline passenger satisfaction using machine learning classification algorithms. The analysis explores passenger characteristics, travel experiences, and service ratings to identify the factors that influence overall satisfaction.

## Objectives

- Understand and clean the airline passenger dataset.
- Perform Exploratory Data Analysis (EDA) and data visualization.
- Prepare features through encoding, scaling, and feature engineering.
- Apply Principal Component Analysis (PCA) for dimensionality reduction.
- Train and compare multiple classification models.
- Perform hyperparameter tuning and evaluate the best-performing model.

## Dataset

The project uses the `Airline_Passenger.csv` dataset, containing passenger demographics, flight information, service ratings, and satisfaction levels.

The target variable is `satisfaction`, with two classes:
- Satisfied
- Neutral or Dissatisfied

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Workflow

1. **Data Understanding and Cleaning:** Examined data types, missing values, duplicates, and inconsistent categorical values.
2. **Exploratory Data Analysis:** Analysed passenger profiles, age, flight distance, service ratings, and feature correlations.
3. **Feature Preparation:** Applied binary encoding, ordinal encoding, and one-hot encoding.
4. **Feature Engineering:** Created a Total Delay feature to combine departure and arrival delays.
5. **Dimensionality Reduction:** Applied PCA with five components.
6. **Model Training:** Implemented Logistic Regression, Decision Tree, and Random Forest classifiers.
7. **Hyperparameter Tuning:** Used RandomizedSearchCV with cross-validation to identify suitable model parameters.
8. **Evaluation:** Compared model performance using accuracy, precision, recall, F1-score, and a confusion matrix.

## Results

The tuned Random Forest classifier achieved approximately **88.7% test accuracy**.

It performed better than Logistic Regression and Decision Tree in the model comparison.

The analysis also highlighted important factors associated with passenger satisfaction, particularly online boarding, inflight Wi-Fi, and travel class.

## Repository Structure

```text
Airline-Passenger-Satisfaction/
│
├── Harisanker_airline_assessment.ipynb
├── Airline_Passenger.csv
└── README.md
```

## Conclusion

This project demonstrates an end-to-end machine learning classification workflow, from data preprocessing and exploratory analysis to model selection, hyperparameter tuning, and evaluation. The findings provide insights into the service-related factors that influence airline passenger satisfaction.
