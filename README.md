# Machine Learning Project: Random Forest Regressor

A simple machine learning workflow demonstrating the use of a **Random Forest Regressor** to predict target values based on feature correlation.

## Overview

This project covers the end-to-end process of building a regression model, from data exploration to evaluation. It includes:

- Analyzing feature correlations (Positive and Negative)
- Splitting data into features (`X`) and target (`y`)
- Dividing the dataset into **Training** and **Test** sets
- Training a **Random Forest Regressor** model
- Evaluating model performance by comparing actual vs. predicted values

## Features

- **Correlation Analysis**: Identifies positive and negative relationships between variables.
- **Data Preprocessing**: Clean separation of features and target variables.
- **Train-Test Split**: Ensures the model is tested on unseen data to prevent overfitting.
- **Model Training**: Utilizes the `RandomForestRegressor` from `scikit-learn`.
- **Evaluation**: Compares actual values against predictions to assess accuracy.

## Prerequisites

Ensure you have the following Python libraries installed:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
