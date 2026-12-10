# Evaluation

The tuned Ridge regression model was evaluated on test data that was not used during training. Mean Absolute Error (MAE) shows the average difference between the predicted and actual vehicle prices. Root Mean Squared Error (RMSE) gives more importance to large prediction errors. Lower MAE and RMSE values indicate better predictions.

A reliable model should have similar cross-validation and test errors. If the test error is much higher than the cross-validation error, the model may be overfitting.

The model coefficients help identify the characteristics associated with vehicle prices. Positive coefficients are associated with higher predicted prices, while negative coefficients are associated with lower predicted prices. Important factors may include vehicle age, mileage, manufacturer, condition, body type, drive type, fuel type, and title status.

These results can help sellers choose reasonable listing prices and help buyers evaluate whether a vehicle's price is reasonable. However, the model has limitations. Missing or inconsistent listing information and factors such as accident history, maintenance history, optional equipment, and local demand may affect prices but may not be fully represented in the dataset.

Overall, the model provides useful information about the main drivers of used-car prices, but its predictions should support business judgment rather than replace it.

## Evaluation Code

```python
# Show the performance of the final model.
print('Best Ridge alpha:', ridge_search.best_params_['model__alpha'])
print(f'Test MAE: ${test_mae:,.2f}')
print(f'Test RMSE: ${test_rmse:,.2f}')

# Compare the models.
display(results_df)

# Show the features associated with higher prices.
print('Features associated with higher prices:')
display(
    coefficient_df
    .sort_values('coefficient', ascending=False)
    .head(10)
)

# Show the features associated with lower prices.
print('Features associated with lower prices:')
display(
    coefficient_df
    .sort_values('coefficient')
    .head(10)
)
```

## Actual Prices Compared with Predicted Prices

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(7, 5))
plt.scatter(y_test, predictions, alpha=0.2)

# A perfect model would place predictions on this red line.
plt.plot(
    [y_test.min(), y_test.max()],
    [y_test.min(), y_test.max()],
    color='red'
)

plt.xlabel('Actual Price')
plt.ylabel('Predicted Price')
plt.title('Actual Prices vs Predicted Prices')
plt.grid()
plt.show()
```

Points close to the red line are good predictions. Points far from the red line represent larger prediction errors.
