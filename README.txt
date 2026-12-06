DATA 534 Final Project – Group 11
Air Quality and Health Outcomes

Team Members:
Aditi Nayak, Natalie Rivas, La’el Williams,
Elizabeth Jackson, and Kashvi Sarup

Project Overview

This project examines how accurately air quality measures can
predict respiratory and cardiovascular health outcomes using
multiple linear regression, LASSO regression, and random forest
regression.

Organization of HTML Files

1. 01_data_preparation.html
Contains data import, data cleaning, variable selection,
train-test split, and exploratory data analysis.

2. 02_linear_regression.html
Contains multiple linear regression models, coefficient
estimates, residual plots, and test MSE calculations.

3. 03_lasso_regression.html
Contains LASSO regression models, five-fold cross-validation
for lambda selection, coefficient estimates, and test MSE
calculations.

4. 04_random_forest.html
Contains random forest regression models, five-fold
cross-validation for mtry selection, variable importance,
and test MSE calculations.

5. 05_model_comparison.html
Contains the comparison of test MSE across all three models,
identification of the best-performing models, and a model
comparison figure. Random forest test MSE values are manually
entered from the results of 04_random_forest.html.

All models use the same 70/30 training and testing datasets
and are evaluated using test mean squared error (MSE).

GitHub Repository:
https://github.com/aditinayak2/DATA534_Final_Project

The repository contains the dataset, R Markdown files,
generated figures, package dependencies, and instructions
for reproducing the analysis.