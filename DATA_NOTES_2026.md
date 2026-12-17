# Data Notes 2026: Observations and Actions

This file records what we found in the 2026 Dublin Bikes and Dublin Airport
weather data, and what we did about each finding. The code for every action
is in `Notebooks/Prepare_Dublin_Bikes_Weather_2026.ipynb`.

Prepared by Xime, December 2026.

## 1. Sources

| Data | Source | File | Time zone |
|---|---|---|---|
| Bikes | Smart Dublin, *Dublinbikes API DCC* | `dublin-bikes_station_status_MMYYYY.csv`, one per month | UTC |
| Weather | Met Éireann, Dublin Airport | `hly532.csv` | UTC |

## 2. Observations and actions

| # | Observation | Evidence | Action taken |
|---|---|---|---|
| 1 | Bike files exist only for **January to June 2026**. July to December were not published yet. | Smart Dublin dataset page, checked 11 Dec 2026 | Series ends 30 June 2026 23:00 UTC. To be extended when new months appear. |
| 2 | Bike timestamps are in **UTC**. | No jump or duplicate at the March clock change | No time-zone shift. Local time (`Europe/Dublin`) added only for calendar features. |
| 3 | Snapshots every 5 minutes, but each station reports only every **5 or 10 minutes**, so one snapshot holds only part of the 115 stations. | Gaps between reports of the same station: mostly 5 and 10 min | We never add stations within a single snapshot. First a **mean per station per hour**, then the **sum over stations**. |
| 4 | **Outage of about 12 days**: 24 Jan 23:55 to 5 Feb 16:55 UTC (no rows at all). | Gap check on snapshot times | Hours kept as rows with blank bike values. **Not filled**, so the model is never trained on invented data. |
| 5 | Shorter outages: 9 Feb 08:20 to 16:40, 9–10 Mar (about 1 h 10 min), and 42 gaps of about 10 minutes. | Same gap check | Short gaps are covered by the completeness rule (row 7). Longer ones stay blank. |
| 6 | **Nightly glitch ("blip") in January 2026**: around 03:15 UTC about 14 stations report almost 0 bikes for one report and then return to the previous value. | Example: 1 Jan 03:00 showed 225 "rentals" and 225 "returns" | Rule: drop a report if it jumps by 5 or more, comes back by 5 or more at the next report, and the values before and after differ by 2 or less. **745 reports removed.** |
| 7 | Some hours have too few snapshots or stations, so the city total would be too low. | `snapshots` and `stations_reporting` per hour | `is_complete` = at least 9 of 12 snapshots **and** at least 90% of the usual number of stations. For incomplete hours the bike values are set to blank. **4,042 of 4,344 hours are complete.** |
| 8 | There is **no "rentals" column**, only bikes parked at each station. | File columns | `rentals_est` = drops in bikes parked between two reports of the same station (at most 15 min apart), and `returns_est` = increases. This is an **estimate**: rebalancing vans and a rental and a return between two reports can hide trips. |
| 9 | `is_renting` stays True at night in these files, so the old 00:00–04:00 closure filter from the first dataset does not apply. | Value counts by hour | All 24 hours kept. The night hours show about 0 rentals, as expected. |
| 10 | Weather 2026 is **complete**: 1 Jan to 1 Dec 2026, no missing hours or values. | Missing-value check | No filling was needed. The code would carry a value forward for at most 3 hours (past values only) and mark it in `weather_imputed`. |
| 11 | Met Éireann gives wind in **knots**. | File legend | Kept as `wind_knots`, the same as the 2025 files. A km/h copy is kept only in the local working file. |
| 12 | Column names differ between the team's years. | 2024, 2025 and 2026 CSVs | The 2026 CSVs use the 2025 names where the meaning is the same (`hour`, `temperature_c`, `rain_mm`, `humidity_pct`, `wind_knots`). |

## 3. Result

- `Dublin_Bikes_City_Hourly_2026.csv`: 4,344 rows, 1 Jan to 30 Jun 2026.
- `Dublin_Weather_Hourly_2026.csv`: 8,017 rows, 1 Jan to 1 Dec 2026.
- `Dublin_Bikes_Weather_Hourly_2026.csv`: 4,344 rows, both joined.
- Estimated rentals peak at **08:00** (about 442 per hour) and **17:00** (about 377 per hour) local time, and are close to 0 between 01:00 and 04:00.

## 4. Open points for the team

1. **Method:** mean per station per hour (2024, 2026) or first reading of the hour (2025)? All years should use one method.
2. **Target:** `rentals_est` (trips) or bikes available?
3. **Test period:** 2026 only covers January to June, with the 12-day gap in January and February. Should the test start on 6 February or on 1 March?
4. **Gaps for ARIMA/SARIMA:** leave blank and handle them in the model, or fill them with past-only methods and mark them?
5. **Public holidays:** `is_irish_holiday` (used in 2024) is not in the 2026 file yet.
