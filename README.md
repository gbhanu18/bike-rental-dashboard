# Bike Rental Performance Dashboard

Interactive Power BI dashboard analysing 2 years of bike-rental data
(731 daily records and 17,379 hourly records) from the UCI Bike Sharing dataset (2011-2012).

**Live preview:** https://gbhanu18.github.io/bike-rental-dashboard/

## What it shows
- KPI cards: average daily rentals, target attainment, days at target, YoY growth, forecast accuracy
- Slicers for year, season and an adjustable daily target (what-if)
- Monthly trend vs target, daily trend, registered vs casual riders
- Demand index by weather and temperature
- Hourly pattern with commuter peaks at 8 AM and 5-6 PM
- Actual vs predicted rentals (forecast MAE 474)

## Key findings
- 2012 rentals were about 64% higher than 2011
- 81% of rentals come from registered users, who commute at 8 AM and 5-6 PM
- Demand is highest in clear weather at 20-30 C

## Tools
Power BI, DAX, Power Query

## Files
- `bikedash.pbix`: Power BI report (open in Power BI Desktop)
- `bikedash_1.pdf`: exported report
- `index.html`: interactive web preview
- `bike_day_clean.csv`, `bike_hour_clean.csv`: cleaned data

## Author
Bhanuprakash Gujjala
