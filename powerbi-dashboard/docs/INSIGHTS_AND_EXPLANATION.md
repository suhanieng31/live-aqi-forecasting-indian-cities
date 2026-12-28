# Insights and How to Explain the Dashboard

## 60-second explanation
I built AirLens India, a three-page Power BI dashboard from my live PM2.5 forecasting project.
It covers six Indian cities from January 2024 to December 2026. The first page gives the headline view:
Delhi has the highest median PM2.5 at 68.4 and 30.5% Poor-or-worse days, while Bengaluru and Chennai
had no Poor-or-worse days in this dataset. The second page shows the seasonal pattern: January median
PM2.5 is about 72, compared with about 20 in August, so winter is the main risk period. The third page
shows model performance. Ridge was the best model with MAE 9.58 and 75% category accuracy, but Delhi is
still the hardest city because of sudden spikes. I also clearly mention that CAMS is modelled grid data,
not CPCB station data.

## Key insights
- Delhi median PM2.5: 68.4; Poor-or-worse days: 30.5%.
- Lucknow median PM2.5: 47.8; Kolkata: 43.3; Mumbai: 28.5; Bengaluru: 19.9; Chennai: 18.9.
- Overall, 44.2% of city-days were Good and 12.2% were Poor or worse.
- January median PM2.5 was about 71.6; August was about 19.6.
- Delhi Poor-or-worse share rose from 23.5% in 2024 to 37.8% in 2026 in this dataset.
- Wind speed had about -0.53 correlation with PM2.5.
- Ridge MAE was 9.58, Random Forest 9.61 and Persistence 9.93.
- Live forecast for 24 Dec 2026: Delhi 275.8 Severe; Kolkata 153.7 and Lucknow 151.4 Very Poor.

## Likely questions
**Why Power BI after Python?** Python builds and evaluates the model; Power BI communicates the insights clearly to non-technical users.
**Why median instead of average?** Median is less affected by extreme pollution spikes.
**Why is Delhi error high?** Delhi values are higher and change sharply, especially in winter.
**What is the limitation?** CAMS grid data can miss local station-level spikes.
