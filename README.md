# Live AQI Forecasting for Indian Cities

Next-day PM2.5 forecasting for **Delhi, Lucknow, Kolkata, Mumbai, Bengaluru and Chennai**, using live air-quality and weather data from the Open-Meteo APIs.

> The air-quality data is CAMS modelled grid data, not CPCB station readings. The category shown is therefore a PM2.5-based estimate, not official CPCB AQI.


![AirLens India Executive Overview Dashboard](assets/01-executive-overview.svg)

## Project Overview

This project answers a practical question:

**Can we forecast tomorrow's PM2.5 level using only information available up to today?**

The notebook fetches live data, converts hourly records into daily data, creates leakage-safe features, compares forecasting models using a time-based test split, and generates a live forecast for tomorrow.

## Key Results

- **156,672 hourly records** analysed
- **6,528 daily city records** created
- **19 leakage-safe features** engineered
- Best model: **Ridge Regression**
- **MAE:** 9.58 µg/m³
- **RMSE:** 15.11 µg/m³
- **R²:** 0.86
- **Category accuracy:** 75.04%

Ridge performed better than Random Forest and the persistence baseline, where tomorrow is assumed to be the same as today.

## Important Insights

- Delhi had the highest median PM2.5 at **68.4 µg/m³**.
- Delhi had **30.5% Poor-or-worse days**.
- Bengaluru and Chennai had no Poor-or-worse days in the analysed dataset.
- January median PM2.5 was about **71.6 µg/m³**, compared with about **19.6 µg/m³** in August.
- Winter is the highest-risk season, especially for Delhi, Lucknow and Kolkata.
- Delhi is the hardest city to forecast because pollution can spike sharply.

## Methodology

1. Fetch hourly air-quality and weather data from Open-Meteo.
2. Check missing values and duplicate city-time records.
3. Convert hourly data to daily data.
4. Require at least 18 hourly PM2.5 readings for a valid daily average.
5. Create lag features for 1, 2, 3 and 7 days.
6. Create 3-day and 7-day rolling averages using only previous days.
7. Add previous-day weather and pollutant features.
8. Add month, day-of-week and winter indicators.
9. Use a chronological train-test split to avoid future-data leakage.
10. Compare Persistence, Ridge Regression and Random Forest.
11. Retrain the best model on all available data and forecast tomorrow.

## Tools Used

- **Python**
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Requests
- Jupyter Notebook
- **Power BI** dashboard pack

## Power BI Dashboard

The `powerbi-dashboard` folder contains a clean three-page dashboard pack:

1. Executive Overview
2. City & Season Deep Dive
3. Forecast & Model Performance

It includes Power BI-ready CSV tables, DAX measures, a custom theme and a step-by-step build guide.

### Dashboard Page 2 — City & Season Deep Dive

![City and Season Deep Dive Dashboard](assets/02-city-season-deep-dive.svg)

### Dashboard Page 3 — Forecast & Model Performance

![Forecast and Model Performance Dashboard](assets/03-forecast-model-performance.svg)

## How to Run

Install the required packages:

```bash
pip install pandas numpy matplotlib requests scikit-learn
```

Then open `live_aqi_forecasting.ipynb` in Jupyter Notebook or Anaconda Navigator and run all cells from top to bottom.

An internet connection is required because the notebook fetches live data.

## Limitations

- CAMS is modelled grid data, so local station-level spikes can be missed.
- One coordinate is used for each city, while pollution can vary within a city.
- The model uses previous-day weather. Forecast weather for the target day could improve accuracy.
- Sudden events such as fog, firecrackers and crop burning remain difficult to predict.

## Author

**Suhani Patel**  
Aspiring Data Scientist  
[GitHub](https://github.com/suhanieng31) · [LinkedIn](https://www.linkedin.com/in/suhani-patel-9a82a7295)
