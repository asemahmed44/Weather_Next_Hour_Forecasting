# Next-Hour Temperature Forecasting

An end-to-end machine-learning project that predicts the temperature one hour ahead using current and historical weather observations.

The project is designed as a time-series forecasting problem rather than a standard random-split regression task. All preprocessing and model evaluation follow chronological order to reduce data leakage and produce a more realistic estimate of future performance.

## Project Overview

- **Problem type:** Supervised regression and time-series forecasting
- **Forecast horizon:** One hour ahead
- **Dataset size:** 96,453 hourly observations
- **Date range:** 2006–2016
- **Target:** Next-hour temperature in degrees Celsius
- **Best model:** Histogram Gradient Boosting Regressor
- **Final test MAE:** 0.544°C
- **Final test RMSE:** 0.749°C
- **Final test R²:** 0.9934
- **Improvement over persistence baseline:** 37.7% MAE reduction

## Repository Structure

```text
.
├── Weather_Next_Hour_Forecasting_Colab.ipynb
├── weatherHistory.csv
└── README.md
```

## Dataset

The dataset contains hourly weather observations with the following fields:

- Date and time
- Weather summary
- Precipitation type
- Temperature
- Apparent temperature
- Humidity
- Wind speed and direction
- Visibility
- Atmospheric pressure
- Daily weather summary

### Data Quality Findings

The preprocessing workflow handles the following issues:

- 24 duplicate timestamps
- 517 missing precipitation-type values
- 1,288 invalid zero-pressure readings
- A constant `Loud Cover` column
- Non-chronological source ordering
- One short gap in the hourly time series

`Daily Summary` is excluded because it describes the full day and may contain information that would not be available at prediction time. `Loud Cover` is excluded because it contains only one value.

## Machine-Learning Workflow

### 1. Time-Series Preparation

The timestamps are converted to UTC, sorted chronologically, deduplicated, and reindexed to an hourly frequency.

### 2. Feature Engineering

The model uses:

- Current weather measurements
- Cyclical hour-of-day features
- Cyclical day-of-year features
- Temperature lags at 1, 2, 3, 6, 24, 48, and 168 hours
- Rolling temperature means over 6, 24, and 168 hours
- Rolling temperature standard deviations over 6, 24, and 168 hours
- One-hot encoded weather summary and precipitation type

All lag and rolling features use only information available at or before the prediction time.

### 3. Chronological Splitting

The data is divided without shuffling:

| Split | Percentage | Purpose |
|---|---:|---|
| Training | 70% | Model fitting |
| Validation | 15% | Model comparison |
| Final test | 15% | One-time final evaluation |

A random split is intentionally avoided because adjacent weather observations are strongly correlated and could produce overly optimistic results.

### 4. Models Compared

- Persistence baseline
- Ridge Regression
- Random Forest Regressor
- Histogram Gradient Boosting Regressor

The persistence baseline assumes that the next-hour temperature will equal the current temperature.

## Results

### Validation Results

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---:|---:|---:|
| Histogram Gradient Boosting | 0.5859 | 0.7835 | 0.9903 |
| Random Forest | 0.5916 | 0.7937 | 0.9900 |
| Ridge Regression | 0.6947 | 0.9082 | 0.9870 |
| Persistence Baseline | 0.8384 | 1.2000 | 0.9772 |

### Final Test Results

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---:|---:|---:|
| Histogram Gradient Boosting | **0.5438** | **0.7493** | **0.9934** |
| Persistence Baseline | 0.8731 | 1.2492 | 0.9818 |

The selected model reduced MAE by approximately **37.7%** compared with the persistence baseline.

## How to Run

### Google Colab

1. Download or clone this repository.
2. Open `Weather_Next_Hour_Forecasting_Colab.ipynb` in Google Colab.
3. Select **Runtime → Run all**.
4. Upload `weatherHistory.csv` when prompted.
5. Run all cells to reproduce the preprocessing, training, evaluation, plots, and saved model.

### Local Environment

Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

Start Jupyter:

```bash
jupyter notebook
```

Then open and run `Weather_Next_Hour_Forecasting_Colab.ipynb`.

## Saved Model

Running the notebook creates:

```text
weather_next_hour_forecaster.joblib
```

The artifact contains:

- The fitted preprocessing pipeline
- The selected regression model
- Feature-column definitions
- The one-hour forecast horizon
- The required historical window

The saved model expects the engineered feature row produced by the notebook. Generating a new forecast requires up to 168 hours of recent weather history.

## Evaluation Metrics

- **MAE:** Average absolute prediction error in degrees Celsius
- **RMSE:** Gives additional weight to larger errors
- **R²:** Proportion of target variance explained by the model

MAE is used as the primary model-selection metric because it is easy to interpret in the original temperature unit.

## Key Strengths

- Real forecasting target rather than predicting a value from the same timestamp
- Leakage-safe chronological evaluation
- Comparison against a meaningful baseline
- Reproducible preprocessing and model pipeline
- Lag, rolling, and cyclical time features
- Final test set used only after model selection
- Permutation-based feature importance
- Complete model artifact saved for reuse

## Limitations

- The dataset represents a single historical weather context and may not generalize to other locations.
- The model predicts only one hour ahead.
- Production use would require a reliable live weather-data source.
- Weather patterns can change over time, so performance should be monitored and the model retrained periodically.
- Forecast quality should be validated on new observations collected after the dataset period.

## Possible Improvements

- Add forecasts for 6, 12, and 24 hours ahead
- Use walk-forward cross-validation
- Tune model hyperparameters with time-series validation
- Compare XGBoost, LightGBM, CatBoost, or dedicated forecasting models
- Add uncertainty intervals around predictions
- Create an API or Streamlit application for interactive forecasts
- Add automated data and model-drift monitoring

## Technologies

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Google Colab / Jupyter Notebook

## License and Data Attribution

Add the original dataset source and its license before publishing the repository. If the dataset license does not permit redistribution, remove `weatherHistory.csv` from the repository and provide download instructions instead.

