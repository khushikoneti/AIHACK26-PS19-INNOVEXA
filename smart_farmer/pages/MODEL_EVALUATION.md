# Model Testing and Evaluation Report – Sasyantra AI

## 1. Overview

Sasyantra AI uses a custom Holt-Winters Seasonal Forecasting Algorithm with exogenous trend adjustments to forecast agricultural market prices.

The model is implemented in TypeScript and is designed to run on CPU without requiring a separate Python machine-learning environment.

## 2. Model Details

- **Model:** Holt-Winters Seasonal + Exogenous Trend
- **Seasonality:** 7-day seasonal period
- **Forecast horizon:** Configurable, default 21 days
- **Parameter tuning:** Grid search over alpha, beta, and gamma values
- **Trend adjustment:** Based on recent crop arrivals and rainfall patterns

## 3. Validation Methodology

The model uses chronological time-split validation.

| Dataset split | Number of days |
|---|---:|
| Training data | 76 days |
| Testing data | 14 days |
| Total | 90 days |

The model parameters are tuned using the training data. Forecasts are then evaluated against the held-out test period.

## 4. Evaluation Results

| Metric | Result |
|---|---:|
| Model MAPE | 2.7% |
| Seasonal Naive Baseline MAPE | 1.5% |
| Up/Down Direction Accuracy | 43% |

### Interpretation

- The model achieved a MAPE of 2.7% on the reported test period.
- The seasonal-naive baseline achieved a lower MAPE of 1.5%.
- The model achieved 43% directional accuracy.

The baseline currently performs better in terms of MAPE. These results indicate that the forecasting algorithm requires further improvement, particularly in predicting price direction and outperforming the baseline.

## 5. Evaluation Metrics

### Mean Absolute Percentage Error (MAPE)

Measures the average percentage difference between actual and predicted prices.

Lower MAPE indicates lower forecasting error.

### Seasonal Naive Baseline

Uses the price from seven days earlier as the prediction for the corresponding weekday.

This provides a simple reference for evaluating the forecasting model.

### Direction Accuracy

Measures the percentage of test observations where the predicted price direction matches the actual price direction.

## 6. Data Preprocessing

The application includes:

- Missing-day interpolation.
- Duplicate-date handling.
- Outlier detection and smoothing using a rolling median and IQR-based thresholds.
- Historical price sorting and preparation.

## 7. Performance and Limitations

The model runs using CPU-based TypeScript implementation.

Current limitations:

- The seasonal-naive baseline performs better than the model on the reported test set.
- Direction accuracy needs improvement.
- Results are based on the available sample dataset and should not be interpreted as guaranteed real-world forecasting performance.
- Further testing with larger, verified historical agricultural datasets is needed.

## 8. Future Improvements

- Improve seasonal parameter tuning.
- Evaluate additional forecasting algorithms.
- Incorporate more historical mandi price records.
- Improve directional prediction.
- Test performance across multiple crops and mandis.
- Compare results across different time periods.

## 9. Conclusion

Sasyantra AI implements a time-series agricultural price forecasting system with chronological validation, baseline comparison, and multiple evaluation metrics.

The current evaluation provides a measurable starting point for further model improvement and validation on real-world agricultural market data.

