# Dataset Documentation – Sasyantra AI

## 1. Overview

Sasyantra AI uses two CSV datasets to support agricultural market price forecasting, transport-cost analysis, and farmer decision support.

The datasets contain sample agricultural market information based on Indian mandi data patterns.

## 2. Dataset 1: Agricultural Market Prices

**File:** `data/sample_prices.csv`

**Description:** Contains sample historical agricultural market prices and related market information for different crops, mandis, and locations.

### Columns

| Column | Description |
|---|---|
| date | Date of market record |
| state | State where the mandi is located |
| district | District of the mandi |
| mandi | Agricultural market name |
| crop | Crop name |
| min_price | Minimum recorded price |
| max_price | Maximum recorded price |
| modal_price | Modal market price |
| arrivals_tonnes | Quantity of crop arrivals in tonnes |
| rainfall_mm | Rainfall measurement in millimetres |
| data_source | Dataset source description |

**Data source:** Sample Dataset (Agmarknet Pattern).

**Data format:** CSV.

**Example:** Tomato market price records from Kurnool, Andhra Pradesh.

## 3. Dataset 2: Agricultural Transport Costs

**File:** `data/transport_costs.csv`

**Description:** Contains sample transportation cost information for agricultural produce across different mandis and districts.

### Columns

| Column | Description |
|---|---|
| crop | Crop being transported |
| state | State of the mandi |
| district | District name |
| mandi | Mandi name |
| distance_km | Distance in kilometres |
| transport_cost_per_quintal | Transportation cost per quintal |

**Data source:** Project-prepared sample data.

**Data format:** CSV.

**Example:** Tomato transportation costs for mandis in Andhra Pradesh, Karnataka, and Maharashtra.

## 4. Dataset Usage

The datasets are used in Sasyantra AI for:

- Agricultural market price analysis.
- Historical price trend analysis.
- Short-term crop price forecasting.
- Long-term market trend forecasting.
- Mandi price comparison.
- Transportation cost comparison.
- Farmer decision-support advisories.

## 5. Data Processing

The application performs data preprocessing operations, including:

- Handling missing date values through interpolation.
- Smoothing price outliers.
- Organizing historical market records.
- Preparing time-series data for forecasting.

## 6. Machine Learning and Evaluation

The project implements a custom Holt-Winters seasonal forecasting algorithm in TypeScript.

Model evaluation includes:

- Mean Absolute Percentage Error (MAPE).
- Seasonal naive baseline comparison.
- Direction accuracy.

## 7. License and Data Availability

The included datasets are sample/project-prepared data and are not represented as an official Agmarknet data download.

No separate third-party dataset license is claimed for these sample records. The data should not be treated as verified live market prices.

If official external datasets are added in the future, their original source, attribution requirements, and license terms will be documented separately.

## 8. Dataset Files

```text
data/
├── sample_prices.csv
└── transport_costs.csv
```

Both datasets are maintained in the project's GitHub repository.

