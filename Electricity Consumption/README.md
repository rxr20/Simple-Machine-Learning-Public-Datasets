# Hourly Electricity Consumption and Production

Hourly time-series data for Romania's electricity consumption and production, with production broken down by energy source.

## Source

- Kaggle: [Hourly Electricity Consumption and Production](https://www.kaggle.com/datasets/stefancomanita/hourly-electricity-consumption-and-production)
- Dataset author: Stefan Comanita
- Latest author update found: 7.5 years of data through March 14, 2026.
- Kaggle lists the dataset license as CC0: Public Domain. Check the Kaggle page for the license attached to the version you download.

## Columns

| Column | Description |
|---|---|
| `DateTime` | Timestamp for the hourly observation. |
| `Consumption` | Total electricity consumed during the hour, reported in MW. |
| `Production` | Total electricity produced during the hour, reported in MW. |
| `Nuclear` | Electricity generation from nuclear power, in MW. |
| `Wind` | Electricity generation from wind power, in MW. |
| `Hydroelectric` | Electricity generation from hydropower, in MW. |
| `Oil and Gas` | Electricity generation from oil and gas, in MW. |
| `Coal` | Electricity generation from coal, in MW. |
| `Solar` | Electricity generation from solar power, in MW. |
| `Biomass` | Electricity generation from biomass, in MW. |

## Possible uses

- Explore hourly, daily, seasonal, and yearly consumption patterns.
- Compare total production with consumption.
- Analyze how the generation mix changes over time.
- Forecast future electricity consumption or production.

## Data notes

- This is time-series data. Preserve chronological order and use time-based train/test splits for forecasting.
- Parse `DateTime` as a datetime value before analysis.
- Check for missing values, duplicated timestamps, and daylight-saving-time irregularities in the version you download.
- The CSV reports energy-system measurements; it does not provide electricity prices.

## Attribution

Source: [Stefan Comanita's Kaggle dataset](https://www.kaggle.com/datasets/stefancomanita/hourly-electricity-consumption-and-production).

