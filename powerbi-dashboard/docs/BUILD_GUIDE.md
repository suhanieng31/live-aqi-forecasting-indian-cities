# AirLens India — Power BI Build Guide

This guide is written in simple steps so you can build and explain the dashboard yourself.

## 1. Import the data
In Power BI Desktop, choose **Get data > Text/CSV** and import these files from the `data` folder:

- `fact_daily_air_quality.csv`
- `dim_city.csv`
- `dim_date.csv`
- `fact_model_predictions.csv`
- `model_results.csv`
- `live_forecast.csv`
- `city_summary.csv`
- `monthly_city_summary.csv`

Keep the table names exactly the same, because the DAX measures use those names.

Check data types:
- `date` and `forecast_date`: Date
- PM2.5, weather and error columns: Decimal Number
- `year`, `month_number`, `is_poor_or_worse`, `is_winter`: Whole Number
- city, category, season and model: Text

## 2. Create relationships
Open **Model view** and create:

- `dim_city[city]` → `fact_daily_air_quality[city]`
- `dim_date[date]` → `fact_daily_air_quality[date]`
- `dim_city[city]` → `fact_model_predictions[city]`
- `dim_city[city]` → `live_forecast[city]`

Use one-to-many relationships and single-direction filtering from dimension to fact table.

## 3. Apply the theme
Go to **View > Themes > Browse for themes** and select `theme/AirLens_Theme.json`.

Set every page size to **16:9**. Use a white/off-white background, dark teal titles and rounded visual borders.

## 4. Add DAX measures
Open `dax/DAX_Measures.txt`. Create the measures one by one using **Home > New measure**.
Format percentage measures as Percentage with 1 decimal place. Format PM2.5 measures with 1 decimal place.

---

# Page 1 — Executive Overview

Title: **AirLens India | Live PM2.5 Forecasting**
Subtitle: **Six cities • Jan 2024–Dec 2026 • CAMS modelled data, not CPCB station readings**

Slicers at the top right:
- City (`dim_city[city]`)
- Year (`dim_date[year]`)

KPI cards:
1. Median PM2.5 — `[Median PM2.5]`
2. Poor-or-worse days — `[Poor or Worse %]`
3. Winter median — `[Winter Median PM2.5]`
4. Best model MAE — use `model_results[mae]` filtered to Ridge, or type 9.58 in a text card
5. Highest forecast — maximum `live_forecast[forecast_pm25]`

Visuals:
- **Line chart:** 30-day trend. Use `dim_date[year_month]` on X-axis, `[Median PM2.5]` on Y-axis and city as Legend. Add a constant line at 60.
- **Bar chart:** City ranking. City on Y-axis, `[Median PM2.5]` on X-axis, sorted descending.
- **Donut chart:** Category mix. `fact_daily_air_quality[category]` as Legend and `[Total Days]` as Values.
- **Column chart:** Live forecast. City on X-axis and `live_forecast[forecast_pm25]` on Y-axis.
- **Insight text box:** “Delhi has the highest median PM2.5 and 30.5% Poor-or-worse days. Bengaluru and Chennai had no Poor-or-worse days in this dataset.”

Main insight to explain: **Delhi and Lucknow are the main risk cities; winter is the danger season.**

---

# Page 2 — City & Season Deep Dive

Slicers: City and Year.

Visuals:
- **Matrix heatmap:** Rows = city, Columns = month_name, Values = median_pm25 from `monthly_city_summary`. Sort months using month_number. Apply conditional background colours from green to red.
- **Clustered column chart:** Season comparison. Season on X-axis, `[Median PM2.5]` on Y-axis, city as Legend.
- **Line chart:** Poor-or-worse trend. Year on X-axis, `[Poor or Worse %]` on Y-axis, city as Legend.
- **Bar chart:** Category share by city. City on Y-axis, `[Total Days]` on X-axis, category as Legend, set to 100% stacked bar.
- **Insight text box:** “Overall median PM2.5 is about 72 in January and 20 in August. Winter pollution is roughly 3.5 times the monsoon level.”

Weather insight to mention if asked: PM2.5 has a negative correlation with wind speed (about -0.53), so calmer days usually trap more pollution. Correlation is not proof of cause.

---

# Page 3 — Forecast & Model Performance

Visuals:
- **Bar chart:** Model MAE from `model_results`. Model on Y-axis, mae on X-axis, sorted ascending.
- **Line chart:** Delhi actual vs Ridge predicted. Filter the visual to Delhi. Date on X-axis; actual_pm25 and ridge_pm25 as Y values.
- **Bar chart:** City-wise Ridge MAE using `[Ridge MAE]` by city.
- **Table:** live_forecast city, yesterday_pm25, forecast_pm25, change_pm25 and forecast_category.
- **KPI cards:** Ridge MAE 9.58, category accuracy 75.0%, improvement over persistence about 3.5%.
- **Limitation text box:** “CAMS is modelled grid data, not CPCB station data. Sudden Delhi spikes are still the hardest to predict.”

Main insight to explain: **Ridge is the best overall model, but Delhi remains the hardest city because its pollution spikes sharply.**

## Final checks before GitHub/portfolio use
- Click every slicer and confirm all visuals update.
- Check that Delhi median PM2.5 shows about 68.4 when no filters are selected.
- Check that Ridge MAE shows about 9.6.
- Save as `AirLens-India-PowerBI-Dashboard.pbix`.
- Export each page as PNG for GitHub if you cannot share the PBIX publicly.
