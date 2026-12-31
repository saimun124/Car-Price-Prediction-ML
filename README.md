# Car Price Prediction Using Linear Regression

## Overview
This machine learning project predicts used car prices based on vehicle specifications using Linear Regression. It trains a regression model on 30 historical car records and estimates prices for 5 new unseen vehicles.

## Features Used for Prediction
- Year: Manufacturing year of the car
- Mileage: Total distance driven
- Engine_Size: Engine capacity in liters
- Horsepower: Engine power output

## Model Workflow
1. Data Loading: Reads 30 historical car records from cars.csv using pandas.
2. Train-Test Split: Splits the dataset into 80% training data and 20% testing data (random_state=42).
3. Model Training: Fits a LinearRegression model from scikit-learn to learn the relationship between vehicle features and Price.
4. Model Evaluation: Evaluates prediction accuracy using the R-squared (R2) score, achieving 0.9727 (97.27%).
5. Price Prediction: Loads 5 new car records from new_cars_practice.csv and predicts their estimated prices.

## Tools Used
- Python
- pandas
- scikit-learn (LinearRegression, train_test_split, r2_score)

## Files in This Repository
- cars.csv: Training dataset containing 30 historical car records and prices.
- new_cars_practice.csv: Input dataset of 5 new cars for price prediction.
- LinearRegression.ipynb: Jupyter/Google Colab notebook containing the model code and output.
- README.md: Project documentation.

## How to Run
1. Install required libraries using pip install pandas scikit-learn.
2. Place cars.csv, new_cars_practice.csv, and LinearRegression.ipynb in the same folder.
3. Open and run all cells in Jupyter Notebook or Google Colab.
