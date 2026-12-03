# DATA 534 Final Project – Group 11

## Project Overview

This project examines how accurately air quality measures can predict respiratory and cardiovascular health outcomes using machine learning methods.

## Dataset

[Air Quality and Health Impact Dataset](https://www.kaggle.com/datasets/rabieelkharoua/air-quality-and-health-impact-dataset) from Kaggle.

**Predictors:** AQI, PM10, PM2_5, NO2, SO2, and O3.

**Outcomes:** RespiratoryCases and CardiovascularCases.

## Machine Learning Methods

- Multiple linear regression
- LASSO regression
- Random forest regression

Model performance will be compared using mean squared error (MSE).

## Team Members

- Aditi Nayak
- Natalie Rivas
- La’el Williams
- Elizabeth Jackson
- Kashvi Sarup

## Repository Structure

| Folder | Description |
|---|---|
| `data/` | Dataset and processed data |
| `analysis/` | R Markdown files for data preparation, modeling, and evaluation |
| `output/` | Generated tables, figures, and model results |

## Project Setup

This project uses `renv` to manage package dependencies and
`here` to ensure reproducible file paths.

1. Clone the GitHub repository.
2. Open `DATA534_Final_Project.Rproj` in RStudio.
3. Run the following command in the R Console:

```r
renv::restore()
```

4. Run or knit `analysis/01_data_preparation.Rmd` to
   generate the shared training and testing datasets and
   cross-validation settings, if they are not already available.
5. Run the assigned modeling R Markdown file.

All models use the same training and testing datasets and
cross-validation folds to ensure a fair comparison.

##Data Dictionary
Record ID
RecordID: A unique identifier assigned to each record (1 to 2392).

Air Quality Metrics
AQI: Air Quality Index, a measure of how polluted the air currently is or how polluted it is forecast to become.
PM10: Concentration of particulate matter less than 10 micrometers in diameter (μg/m³).
PM2_5: Concentration of particulate matter less than 2.5 micrometers in diameter (μg/m³).
NO2: Concentration of nitrogen dioxide (ppb).
SO2: Concentration of sulfur dioxide (ppb).
O3: Concentration of ozone (ppb).

Weather Conditions
Temperature: Temperature in degrees Celsius (°C).
Humidity: Humidity percentage (%).
WindSpeed: Wind speed in meters per second (m/s).

Health Impact Metrics
RespiratoryCases: Number of respiratory cases reported.
CardiovascularCases: Number of cardiovascular cases reported.
HospitalAdmissions: Number of hospital admissions reported.
Target Variable: Health Impact Class
HealthImpactScore: A score indicating the overall health impact based on air quality and other related factors, ranging from 0 to 100.
HealthImpactClass: Classification of the health impact based on the health impact score:
0: 'Very High' (HealthImpactScore >= 80)
1: 'High' (60 <= HealthImpactScore < 80)
2: 'Moderate' (40 <= HealthImpactScore < 60)
3: 'Low' (20 <= HealthImpactScore < 40)
4: 'Very Low' (HealthImpactScore < 20)