# CrazyWeather

Is this rain unusual? CrazyWeather compares the past week's rain in a place with the same time of year in every past year (back to 1940), and tells you when it last happened.

**Live:** https://edwinofsakh.github.io/crazyweather/

## What it does
- Pick an Israeli city, search any town, or use your location.
- Pick any date back to 1940, or step day by day.
- Measures: wettest 1, 3, 7 and 14 days; rainy days out of 7 and 14 (gaps allowed); longest run of rainy days. A rainy day is 1 mm or more.
- Each measure is ranked against the same time of year (±10 days) in past years: Normal, Unusual, Very unusual or Record.
- Share: an image card (native share sheet on phones, download on desktop), WhatsApp, Telegram, or a copied link.
- Languages: English, עברית, Русский, العربية, Français, Español (right-to-left layout for Hebrew and Arabic).

## Shareable links
Every view has its own URL:

| Parameter | Example | Meaning |
|---|---|---|
| `city` | `haifa` | One of the built-in cities |
| `lat`, `lon`, `name` | `lat=32.7&lon=35.3&name=Nazareth` | Any other place |
| `date` | `2026-12-11` | Last day of the week to analyse (default: yesterday) |
| `years` | `10`, `30`, `all` | How many past years to compare with (default 30) |
| `lang` | `he` | `en`, `he`, `ru`, `ar`, `fr`, `es` |

Example: https://edwinofsakh.github.io/crazyweather/?city=haifa&date=2026-12-11&lang=he

## Adding a language
Open `i18n.js`, copy the `en` block, translate it, and add the code to `LANG_ORDER`. Add the city names to `CITIES` too.

## Data
Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0): ERA5 reanalysis for history, forecast models for the last 31 days. The data is modelled, not rain-gauge readings.

The site is static (`index.html`, `i18n.js`, `og.png`), with no build step. It caches data in the browser to stay within Open-Meteo's free, non-commercial limits: past decades are kept permanently, the current year is refreshed daily, recent days hourly.
