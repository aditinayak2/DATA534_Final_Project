# DATA 534 Final Project – Group 11

## Project Overview

This project examines how accurately air quality measures can predict respiratory and cardiovascular health outcomes using machine learning methods.

## Dataset

[Air Quality and Health Impact Dataset](https://www.kaggle.com/datasets/rabieelkharoua/air-quality-and-health-impact-dataset) from Kaggle.

The dataset contains 5,811 observations and 15 variables. It is a synthetic dataset designed to represent air quality and associated health outcomes.

**Predictors:** AQI, PM10, PM2_5, NO2, SO2, and O3.

**Outcomes:** RespiratoryCases and CardiovascularCases.

## Machine Learning Methods

- Multiple linear regression
- LASSO regression
- Random forest regression

Separate regression models are developed for each outcome.

The dataset is divided into 70% training data and 30% testing data. Five-fold cross-validation is used for hyperparameter tuning in LASSO and random forest regression. Multiple linear regression does not require hyperparameter tuning.

All models are evaluated using mean squared error (MSE) on the same held-out test dataset to ensure a fair comparison.

## Team Members

- Aditi Nayak
- Natalie Rivas
- La’el Williams
- Elizabeth Jackson
- Kashvi Sarup

## Repository Structure

 `data/` - Raw dataset and prepared training and testing datasets 
 `analysis/` - R Markdown files for data preparation, modeling, and evaluation 
 `output/` - Generated figures and analysis outputs 

## Project Setup

This project uses `renv` to manage package dependencies and
`here` to ensure reproducible file paths.

1. Clone the GitHub repository.
2. Open `DATA534_Final_Project.Rproj` in RStudio.
3. Run the following command in the R Console:

```r
renv::restore()
```

4. Run or knit the R Markdown files in the order listed below.

## Analysis Workflow


 `01_data_preparation.Rmd` - Data cleaning, variable selection, train-test split, exploratory data analysis, and saving prepared datasets 
 `02_linear_regression.Rmd` - Multiple linear regression, coefficient estimates, residual plots, and test MSE 
 `03_lasso_regression.Rmd` - LASSO regression, five-fold cross-validation, lambda selection, coefficient estimates, and test MSE 
 `04_random_forest.Rmd` - Random forest regression, five-fold cross-validation, mtry tuning, variable importance, and test MSE 
 `05_model_comparison.Rmd` - Comparison of test MSE across all three models, identification of the best-performing models, and visualization 

The random forest test MSE values used in the model comparison file are obtained from the results generated in `04_random_forest.Rmd`.

Generated figures are saved in the `output/` directory.

## Data Dictionary

### Record ID

- **RecordID:** Unique identifier assigned to each record.

### Air Quality Metrics

- **AQI:** Air Quality Index.
- **PM10:** Concentration of particulate matter less than 10 micrometers in diameter (μg/m³).
- **PM2_5:** Concentration of particulate matter less than 2.5 micrometers in diameter (μg/m³).
- **NO2:** Concentration of nitrogen dioxide (ppb).
- **SO2:** Concentration of sulfur dioxide (ppb).
- **O3:** Concentration of ozone (ppb).

### Weather Conditions

- **Temperature:** Temperature in degrees Celsius (°C).
- **Humidity:** Humidity percentage (%).
- **WindSpeed:** Wind speed in meters per second (m/s).

### Health Impact Metrics

- **RespiratoryCases:** Number of respiratory cases.
- **CardiovascularCases:** Number of cardiovascular cases.
- **HospitalAdmissions:** Number of hospital admissions.
- **HealthImpactScore:** Overall health impact score ranging from 0 to 100.
- **HealthImpactClass:** Classification of health impact based on HealthImpactScore.

### Health Impact Classification

- **0 – Very High:** HealthImpactScore >= 80
- **1 – High:** 60 <= HealthImpactScore < 80
- **2 – Moderate:** 40 <= HealthImpactScore < 60
- **3 – Low:** 20 <= HealthImpactScore < 40
- **4 – Very Low:** HealthImpactScore < 20

Only the six selected air quality predictors and two health outcomes
(RespiratoryCases and CardiovascularCases) are used in the final analysis.