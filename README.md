# Used-Car Price Prediction

Predicting the selling price of used cars from their age, engine power, mileage driven and fuel type, comparing simple, multiple and polynomial linear regression.

Data Science Methodology course project, Faculty of Computers and Data Science, Alexandria University.

## What's in the notebook

1. **Cleaning:** unit columns renamed, car age derived from the model year, outliers removed.
2. **Exploration:** price distributions and correlations with seaborn.
3. **Modelling:** one-hot encoding for fuel type, scaling, then:

| Model | Features | R² (test) |
|---|---|---|
| Simple linear regression | max power | 0.59 |
| Multiple linear regression | power, age, km driven, fuel | 0.64 |
| Polynomial (degree 3) | power, age, km driven, fuel | 0.70 |
| Polynomial (degree 4) | max power | 0.71 |

**Takeaway:** price grows non-linearly with engine power, so polynomial terms add about 0.07–0.1 R² over a straight line.

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Car_sales.ipynb
```

Place `Car_details.csv` in a `data/` folder next to the notebook. (The dataset is the public "Vehicle dataset from CarDekho" on Kaggle.)

## Tech stack

Python · pandas · scikit-learn · matplotlib · seaborn
