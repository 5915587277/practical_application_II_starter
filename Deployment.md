# Deployment

A tuned Ridge regression model was developed to estimate used-car prices and identify the vehicle characteristics most strongly associated with price. The model was trained using features such as vehicle age, mileage, manufacturer, condition, body type, fuel type, drive type, transmission, and title status.

## Primary Findings

- Newer vehicles generally have higher prices.
- Vehicles with lower mileage tend to be more valuable.
- Manufacturer and vehicle type can have a strong influence on price.
- Vehicles in better condition generally command higher prices.
- Clean-title vehicles are usually worth more than vehicles with salvage or rebuilt titles.
- Drive type, fuel type, transmission, and engine characteristics can also affect price.

## Recommendations for Used-Car Dealers

Dealers should prioritize newer, lower-mileage vehicles with clean titles and desirable combinations of manufacturer, body type, and condition. Vehicles with high mileage, older model years, poor condition, or title problems should be purchased only when their acquisition price allows room for a lower resale value.

The model can be used as a pricing-support tool. A dealer can enter a vehicle's characteristics and receive an estimated market price. The dealer can then compare the model's estimate with the asking price to identify potentially underpriced vehicles and avoid overpaying for inventory.

## Limitations and Next Steps

The predictions should not be treated as guaranteed prices. Local demand, accident history, maintenance records, optional equipment, and changes in the market may not be fully represented in the dataset. The model should support dealer experience rather than replace it.

The model should be retrained periodically with newer vehicle data so that its recommendations continue to reflect current market conditions. Dealers should also monitor prediction errors and collect additional information about local demand, vehicle history, and optional features when possible.
