# Logistics Data Analyst
# Delivery Delay and Cost Analysis

Exploratory analysis and predictive modelling on a 25,000-record delivery logistics dataset. The project looks at what drives delivery delays, tests whether weather is associated with delay, and checks how well delivery time and delay status can be predicted from information available at dispatch.

## Key findings

- **Weather matters.** Stormy (41%) and rainy (37%) deliveries are delayed far more often than clear (17%) or cold (16%) ones. A chi-square test confirms the association (p ≈ 1e-290). This is an association, not proof of cause.
- **Delay time is predictable from dispatch data, but only partly.** A linear model with all dispatch-time features cuts the mean absolute error from 2.51 h (mean baseline) to 1.28 h, and explains 73% of the variation in delivery time (R² = 0.73).
- **Delay is classifiable.** Logistic regression reaches 89.8% accuracy on held-out data, against a 73.3% majority-class baseline. Precision and recall for delayed deliveries are both 0.81.
- **Delays hurt customer ratings.** Average rating is 4.21 for on-time deliveries and 2.18 for delayed ones.

## Dataset

25,000 rows and 15 columns: delivery partner, package type and weight, vehicle type, delivery mode, region, weather, distance, delivery time, expected time, cost, rating, and delay status.

Data cleaning included:
- Converting `delivery_time_hours` and `expected_time_hours` from timestamp-like strings. The hour values had been stored as integers and parsed as nanoseconds, so the code recovers them from the nanosecond component.
- Keeping IQR outliers (delivery time above 14 h, 203 records) rather than dropping them, because they are real late deliveries.
- Adding a row-level `record_id`, since 500 `delivery_id` values are non-integers and some repeat across deliveries.
- Checking for missing values and exact duplicates (none found).

To avoid leakage, models use only features known at dispatch. The outcome columns `delayed`, `delivery_status`, and `delivery_rating` are never used as inputs.

## Project structure

```
.
├── Logistics_Data_Analyst_Intern.ipynb   # full analysis
├── Delivery_Logistics.csv                # dataset (or see Getting the data)
├── images/                               # charts used in this README
└── README.md
```

## Getting the data

The notebook reads `Delivery_Logistics.csv` from the working directory. Place the file next to the notebook, or upload it to the Colab session before running.

## Methods

| Question | Method | Result |
|---|---|---|
| Is weather associated with delay? | Chi-square test of independence | χ² = 1354.5, df = 5, p ≈ 1e-290 |
| Predict delivery time | Mean baseline vs. linear regression (2 features and all features) | Best MAE 1.28 h, RMSE 1.62 h, R² 0.73 |
| Predict delayed or not | Logistic regression vs. majority-class baseline | Accuracy 0.90 vs. 0.73 baseline |

## Limitations

- The dataset has no route, traffic, or driver information, so some of the variation in delivery time cannot be explained.
- Some relationships are unusually strong (for example, distance vs. cost correlation of 0.99), so the results should be checked against real operational data before being used for decisions.
- Linear models are a simple baseline. Tree-based models could improve the regression and classification results.

## Tools Used

Python · pandas · NumPy · scikit-learn · SciPy · matplotlib · Jupyter Notebook · Google Colab
