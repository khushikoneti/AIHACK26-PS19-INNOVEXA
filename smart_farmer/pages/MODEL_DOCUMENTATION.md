# Model Documentation – Sasyantra AI

## 1. Model Overview

Sasyantra AI uses a custom Holt-Winters Seasonal Forecasting Algorithm with exogenous trend adjustments to predict agricultural market prices.

The forecasting algorithm is implemented directly in TypeScript.

## 2. Model Implementation

**Implementation file:** `server/mlEngine.ts`

The implementation includes:

- Data loading from CSV datasets.
- Historical price preprocessing.
- Missing-value interpolation.
- Outlier detection and smoothing.
- Holt-Winters seasonal forecasting.
- Automatic parameter tuning.
- Forecast uncertainty estimation.
- Model evaluation and baseline comparison.

## 3. Forecasting Algorithm

The project uses additive Holt-Winters exponential smoothing.

The model estimates three components:

1. Level – The current average price level.
2. Trend – The direction and rate of price movement.
3. Seasonality – Repeating weekly price patterns.

A seasonal period of seven days is used.

## 4. Parameter Optimization

The model automatically evaluates combinations of:

- Alpha: 0.25, 0.40, 0.55
- Beta: 0.08, 0.16, 0.28
- Gamma: 0.15, 0.30

The combination with the lowest training residual mean squared error is selected.

## 5. Additional Adjustments

The forecasting system incorporates:

- Recent crop arrival-volume changes.
- Recent rainfall measurements.
- Damped trend extrapolation.
- Prediction uncertainty intervals.

These adjustments help provide additional context for agricultural market forecasts.

## 6. Model Reproducibility

The model does not require a separately serialized model-weight file.

Its forecasting logic and parameter optimization are implemented in TypeScript and executed using the available historical CSV datasets.

To reproduce the application:

```bash
npm install
npm run dev
```

To build the application:

```bash
npm run build
```

The forecasting algorithm can be inspected in `server/mlEngine.ts`.

## 7. Model Evaluation

The implementation includes:

- Mean Absolute Percentage Error (MAPE).
- Seasonal naive baseline MAPE.
- Direction accuracy.
- Chronological training and testing split.

Refer to `MODEL_EVALUATION.md` for the reported evaluation results.

## 8. Model Files

The project maintains its forecasting implementation as source code rather than a separately serialized model artifact.

| File | Purpose |
|---|---|
| `server/mlEngine.ts` | Forecasting algorithm and evaluation |
| `data/sample_prices.csv` | Historical sample market prices |
| `data/transport_costs.csv` | Agricultural transport-cost data |

## 9. Future Improvements

- Evaluate additional time-series forecasting algorithms.
- Improve directional prediction.
- Validate with larger real-world agricultural datasets.
- Compare model performance across multiple crops and mandis.
