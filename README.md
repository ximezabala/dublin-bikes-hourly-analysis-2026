# Dublin Bikes Hourly Analysis 2026

My contribution to the Women ReBOOT team capstone project was to prepare
the 2026 hourly bike availability and weather data for Dublin.

## Method

1. Downloaded the monthly station files (January to June 2026) and the
   Dublin Airport hourly weather file.
2. Removed one-report glitches ("blips"), for example the nightly drop to
   almost 0 bikes at 03:15 UTC in January.
3. For each station and hour, took the **mean** number of bikes parked, then
   added the stations together to get one value per hour for the whole city.
4. Estimated rentals from drops in bikes parked between two reports of the
   same station (`rentals_est`). The files have no rentals column, so this is
   an estimate and probably a little low.
5. Marked an hour as complete when it has at least 9 of 12 five-minute
   snapshots and at least 90% of the usual number of stations. For incomplete
   hours the bike values are left blank.
6. Joined the hourly bike totals with weather observations from Dublin Airport.

All times are UTC.

## Data coverage

- Bikes: 4,344 hourly rows (1 January to 30 June 2026). 4,042 hours are
  complete and 302 are left blank. The longest gap is 25 January to
  5 February 2026, when no station data was published.
- Weather: 8,017 hourly rows (1 January to 1 December 2026), with no missing
  hours.
- July to December 2026 bike files were not published when this data was
  prepared.

## Project files

- `Notebooks/` contains the Python notebook that downloads, cleans and joins
  the data.
- `Processed_Data/` contains the hourly bike, weather and combined CSVs.
- `Raw_Data/` (not in Git, about 600 MB) is created by the notebook for the
  original downloads.

## Columns

| Column | Meaning |
|---|---|
| `hour` | Start of the hour, UTC |
| `avg_bikes_available` | Bikes parked in all of Dublin (mean of each station in the hour, added over stations) |
| `avg_docks_available` | Free docks in all of Dublin, same method |
| `total_capacity` | Total docks of the stations that reported |
| `stations_reporting` | Stations with at least one report in the hour |
| `stations_renting` | Stations that were renting (sum of each station's share of reports) |
| `rentals_est` / `returns_est` | Estimated bikes taken / returned in the hour |
| `snapshots` | Five-minute snapshots in the hour (12 = full) |
| `is_complete` | True if the hour has enough data to use |
| `temperature_c`, `rain_mm`, `humidity_pct`, `wind_knots`, `sunshine_h` | Dublin Airport weather |
| `weather_imputed` | True if a weather value was filled from the previous hour |

## Data sources

- [Dublin City Council — Dublin Bikes station data](https://data.smartdublin.ie/dataset/dublinbikes-api)
- [Met Éireann — Dublin Airport hourly weather](https://data.gov.ie/en_GB/dataset/dublin-airport-hourly-data)
