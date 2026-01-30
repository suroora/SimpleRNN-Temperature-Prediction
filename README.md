# SimpleRNN Temperature Prediction
## Objective

Predict next-step temperature using a SimpleRNN model based on
historical weather data.

## Dataset

Uses the provided `weatherHistory.csv`.

Features: - Temperature (C) - Humidity - Wind Speed (km/h) - Pressure
(millibars)

Target: - Temperature (C)

## Files

-   DL Assignment -2.ipynb -- Complete notebook
-   README.md -- Instructions

## Steps Implemented

1.  Data loading & cleaning
2.  MinMax normalization
3.  Sequence creation (24 past records)
4.  SimpleRNN model
5.  Training with validation
6.  Evaluation (RMSE, MAE, R2)
7.  Next-step forecasting

## How to Run

1.  Place `weatherHistory.csv` in the same folder as the notebook.
2.  Open the notebook.
3.  Run all cells from top to bottom.

## Libraries

-   pandas
-   numpy
-   matplotlib
-   scikit-learn
-   tensorflow / keras
