# Dublin Bikes Hourly Analysis 2026

My contribution to the Women ReBOOT team capstone project was to prepare
the 2026 hourly bike availability and weather data for Dublin.

## Method

1. Downloaded the monthly station files (January to June 2026) and the
   Dublin Airport hourly weather file.
2. Removed one-report glitches ("blips"), for example the nightly drop to
   almost 0 bikes at 03:15 UTC in January.
3. Counted only bikes available **to rent**: a station with rentals disabled
   (`is_renting` False) counts 0 bikes.
4. For each station and hour, took the **mean** number of bikes available, then
   added the stations together to get one value per hour for the whole city.
5. Marked an hour as complete when at least **102 stations** reported in it
   (same rule as 2024 and 2025). For incomplete hours the bike value is left
   blank. Nothing is filled in.
6. Joined the hourly bike totals with weather observations from Dublin Airport.
7. Built the final file in the team format (8 columns, see below): bikes
   rounded to whole numbers, and weekend and Irish public holiday flags taken
   from the Dublin local date.

All times are UTC.

## Data coverage

- Bikes: 4,344 hourly rows (1 January to 30 June 2026). 4,048 hours are
  complete and 296 are left blank. The longest gap is 25 January to
  5 February 2026, when no station data was published.
- Weather: 8,017 hourly rows (1 January to 1 December 2026), with no missing
  hours.
- July to December 2026 bike files were not published when this data was
  prepared.

## Project files

- `Notebooks/Prepare_Dublin_Bikes_Weather_2026.ipynb` downloads, cleans and
  joins the data (slow: reads about 450 MB of raw files).
- `Notebooks/Build_Final_Dataset_2026.ipynb` turns that result into the final
  team file (fast: reads one CSV).
- `Processed_Data/` contains the CSVs. **`Dublin_Bikes_Hourly_2026_final.csv`
  is the file the team uses**; the other CSVs are intermediate.
- `Raw_Data/` (not in Git, about 600 MB) is created by the first notebook for
  the original downloads.
- `DATA_NOTES_2026.md` lists what we found in the data and what we did.

## How to run

```
pip install -r requirements.txt
```

Then run the two notebooks in order, from the `Notebooks/` folder.

## Final file: `Dublin_Bikes_Hourly_2026_final.csv`

Same 8 columns, in the same order, as the 2024 and 2025 files.

| Column | Meaning |
|---|---|
| `timestamp` | Start of the hour, UTC (`2026-01-01 00:00:00+00:00`) |
| `total_available_bikes` | Bikes available to rent in all of Dublin, whole number. Blank when fewer than 102 stations reported |
| `stations_reporting` | Stations with at least one report in the hour |
| `rain` | Rainfall in the hour, mm |
| `wind_speed` | Mean wind speed, knots |
| `temperature` | Air temperature, °C |
| `is_weekend` | 1 for Saturday or Sunday (Dublin local date), else 0 |
| `is_irish_holiday` | 1 for an Irish public holiday (Dublin local date), else 0 |

## Intermediate columns (`Dublin_Bikes_Weather_Hourly_2026.csv`)

| Column | Meaning |
|---|---|
| `hour` | Start of the hour, UTC |
| `avg_bikes_available` | Bikes available to rent in all of Dublin (mean of each station in the hour, added over stations), with decimals |
| `avg_docks_available` | Free docks in all of Dublin, same method |
| `total_capacity` | Total docks of the stations that reported |
| `stations_reporting` | Stations with at least one report in the hour |
| `stations_renting` | Stations that were renting (sum of each station's share of reports) |
| `rentals_est` / `returns_est` | Estimated bikes taken / returned in the hour (not used by the team) |
| `snapshots` | Five-minute snapshots in the hour (12 = full) |
| `is_complete` | True if at least 102 stations reported in the hour |
| `temperature_c`, `rain_mm`, `humidity_pct`, `wind_knots`, `sunshine_h` | Dublin Airport weather |
| `weather_imputed` | True if a weather value was filled from the previous hour |

## Data sources

- [Dublin City Council — Dublin Bikes station data](https://data.smartdublin.ie/dataset/dublinbikes-api)
- [Met Éireann — Dublin Airport hourly weather](https://data.gov.ie/en_GB/dataset/dublin-airport-hourly-data)
