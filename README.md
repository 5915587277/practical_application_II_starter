# Practical Application II: What Drives the Price of a Car?

## Overview

This project looks at what makes a used car more or less expensive. It follows the CRISP-DM process to understand the business problem, clean the data, build models, check their performance, and share useful findings with used-car dealers.

You can view the complete analysis in the [vehicle price notebook](prompt_II.ipynb).

## Dataset

The project uses `data/vehicles.csv`. It contains used-car listings with information such as:

- Price and model year
- Manufacturer and model
- Mileage
- Vehicle condition
- Title status
- Fuel and transmission type
- Drive type, cylinders, and body type

The original data has missing values, duplicate rows, inconsistent categories, and some unrealistic prices, years, and mileage values. These issues are handled before the models are trained.

The raw CSV is not stored in this GitHub repository because it is a large course dataset. Obtain `vehicles.csv` from the course materials and place it in the `data` folder before running the notebook.

## Analysis

The notebook follows these steps:

1. Treats car-price prediction as a regression problem, with `price` as the value to predict.
2. Checks the data's size, columns, data types, missing values, duplicate rows, and basic statistics.
3. Removes duplicate rows and filters out unrealistic price, year, and mileage values.
4. Creates a `vehicle_age` feature from the model year.
5. Divides the cleaned data into training and test sets.
6. Fills in missing values, scales the numerical columns, and converts categories into numerical columns.
7. Compares Linear Regression, Ridge, and LASSO with three-fold cross-validation.
8. Uses all training rows during model comparison.
9. Tests several Ridge `alpha` values on all training rows and selects the best one.
10. Trains the selected Ridge model on all the training data.
11. Tests the final model on data it has not seen before.
12. Examines the model coefficients to find features connected with higher and lower prices.

## Summary of Findings

The analysis suggests that:

- Newer vehicles are generally more expensive.
- Vehicles with lower mileage usually have higher prices.
- Manufacturer and body type can make a large difference in price.
- Vehicles in better condition are usually worth more.
- Clean-title vehicles are generally worth more than salvage or rebuilt-title vehicles.
- Fuel type, drive type, transmission, and engine details can also affect price.

The final Ridge model estimates vehicle prices while using regularization to reduce overfitting. Positive model coefficients are connected with higher predicted prices. Negative coefficients are connected with lower predicted prices. These are relationships found in the data, but they do not prove that one feature directly causes the price to change.

## Model Results

After cleaning the data, the model used 290,272 training rows and 72,569 test rows. All training rows were used for model comparison and tuning.

- Ridge had the lowest cross-validation RMSE: **$7,991.27**.
- Linear Regression had a cross-validation RMSE of **$7,991.47**.
- LASSO had a cross-validation RMSE of **$7,993.10**.
- The best Ridge `alpha` was **1**.
- The final Ridge model had a test MAE of **$5,559.43**.
- The final Ridge model had a test RMSE of **$7,936.89**.

The model connected features such as Ferrari, Tesla, 12-cylinder engines, diesel fuel, Porsche, and clean titles with higher predicted prices. Greater vehicle age had a strong connection with lower predicted prices.

## Recommendations for Dealers

Dealers should pay close attention to a vehicle's age, mileage, manufacturer, body type, condition, and title status. Newer, lower-mileage vehicles with clean titles are often stronger choices for inventory.

Older cars, high-mileage cars, and vehicles with title problems may still be good purchases if their purchase price is low enough to leave room for profit.

The model can help a dealer compare a predicted price with a seller's asking price. However, it should support the dealer's judgment rather than replace it. Accident history, maintenance, optional equipment, local demand, and current market conditions may not be fully included in the data.

## Running the Notebook

Open [prompt_II.ipynb](prompt_II.ipynb) in Jupyter Notebook or JupyterLab and run the cells from top to bottom. Keep the notebook in this folder so it can find `data/vehicles.csv`.

Model comparison and tuning may take a while because cross-validation trains several models using all training rows. The selected model is then trained on the full training dataset.
