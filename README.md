# Live AQI Forecasting for Indian Cities

I built this project to answer one question: **can I estimate tomorrow's PM2.5 level using only data available today?**

The notebook collects live air-quality and weather data for Delhi, Lucknow, Kolkata, Mumbai, Bengaluru and Chennai from Open-Meteo. The air-quality values come from CAMS modelled grid data, so they are not the same as readings from a CPCB station. For the same reason, the category in this project is a PM2.5-based estimate, not the official multi-pollutant AQI.

![AirLens India dashboard overview](assets/01-executive-overview.svg)

## What I did

- Downloaded hourly air-quality and weather data from January 2024.
- Checked missing values and duplicate city-time records.
- Converted the hourly data into daily averages. A day was used only when at least 18 hourly PM2.5 values were available.
- Created previous-day, 2-day, 3-day and 7-day lag features.
- Added rolling averages, previous-day weather, pollutant values and seasonal features.
- Split the data by date instead of shuffling it, because this is a forecasting problem.
- Compared a persistence baseline, Ridge Regression and Random Forest.

## Result

Ridge Regression worked best on the test data:

- MAE: **9.58 µg/m³**
- RMSE: **15.11 µg/m³**
- R²: **0.86**
- PM2.5 category accuracy: **75.04%**

Delhi was the most difficult city to forecast. Its median PM2.5 was 68.4 µg/m³, and 30.5% of its days were Poor or worse. Bengaluru and Chennai were much cleaner in this dataset.

Season also made a big difference. The overall January median was around 71.6 µg/m³, while August was around 19.6 µg/m³.

## Power BI dashboard

**Download the Power BI dashboard:** [AirLens-India-PowerBI-Dashboard.pbix](powerbi-dashboard/AirLens-India-PowerBI-Dashboard.pbix)

I prepared a three-page Power BI dashboard pack called **AirLens India**:

1. Executive Overview
2. City & Season Deep Dive
3. Forecast & Model Performance

The repository contains the dashboard data, DAX measures, theme and build guide in the `powerbi-dashboard` folder.

![City and season dashboard](assets/02-city-season-deep-dive.svg)

![Forecast and model performance dashboard](assets/03-forecast-model-performance.svg)

## Run the notebook

```bash
pip install pandas numpy matplotlib requests scikit-learn
```

Open `live_aqi_forecasting.ipynb` in Jupyter Notebook or Anaconda Navigator and run the cells from top to bottom. Internet access is needed because the notebook fetches live data.

## Limitations

- CAMS gives modelled grid values, so a local pollution spike near one road or factory may not appear.
- I used one coordinate for each city, but pollution can change a lot within the same city.
- The model uses previous-day weather. Adding a proper weather forecast may improve it.
- Events such as fog, firecrackers and crop burning can still cause sudden changes that are hard to predict.

## What I would improve next

I would like to compare this data with CPCB or OpenAQ station readings and then test whether forecast weather improves the Delhi predictions.
