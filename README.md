# CrazyWeather

Is this rain unusual? CrazyWeather compares the past week's rain in a place with the same time of year in every past year (back to 1940), and tells you when it last happened.

**Live:** https://edwinofsakh.github.io/crazyweather/

## What it does
- Pick an Israeli city, search any town, or use your location.
- Pick any date back to 1940 (or step day by day).
- Measures: wettest 1, 3, 7 and 14 days; rainy days out of 7 and 14 (gaps allowed); longest run of rainy days. A rainy day is 1 mm or more.
- Each measure is ranked against the same time of year (±10 days) in past years: Normal, Unusual, Very unusual or Record.

## Data
Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0): ERA5 reanalysis for history, forecast models for the last 31 days. Data is modelled, not rain-gauge readings.

The page is a single static `index.html` with no build step. It caches data in the browser to stay within Open-Meteo's free, non-commercial limits.
