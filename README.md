# Startup Profit Prediction

Predicts the profit of a startup with linear regression, from its spending on R&D, administration and marketing, and its state.

## Data

`50_Startups_dataset.csv` has 50 startups from New York, California and Florida.

## Steps

1. Explore how R&D spending relates to profit
2. Turn the state into number columns
3. Split into 80% training and 20% test data, then scale the features to 0 to 1
4. Train a linear regression model and check it on the test data
5. Tune Ridge and Lasso with 5-fold cross-validation

## Results

| Data | R² |
|---|---|
| Training, 40 startups | 0.950 |
| Test, 10 startups | 0.935 |

R&D spending has by far the largest effect in the model. The test set has only 10 startups, so the test score can change a lot with another split.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open `Machine learning linear regression 2nd file .ipynb`.
