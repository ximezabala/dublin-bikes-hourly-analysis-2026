# Data Notes 2026: Observations and Actions

This file records what we found in the 2026 Dublin Bikes and Dublin Airport
weather data, and what we did about each finding. The code for every action
is in `Notebooks/Prepare_Dublin_Bikes_Weather_2026.ipynb`, and the final team
file is built in `Notebooks/Build_Final_Dataset_2026.ipynb`.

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
| 6 | **Nightly glitch ("blip") in January 2026**: around 03:15 UTC about 14 stations report almost 0 bikes for one report and then return to the previous value. | 582 of the 745 removed reports are at 03:15 UTC; without the rule, 1 Jan 03:00 showed a sudden drop of about 225 bikes | Rule: drop a report if it jumps by 5 or more, comes back by 5 or more at the next report, and the values before and after differ by 2 or less. **745 reports removed.** |
| 7 | Some hours have too few stations, so the city total would be too low. | `stations_reporting` per hour: 115 or 114 stations in almost every hour, none between 34 and 112 | `is_complete` = at least **102 stations** reported (team rule, same as 2024 and 2025; replaces our first rule of 9 of 12 snapshots and 90% of stations). For incomplete hours the bike value is left blank. **4,048 of 4,344 hours are complete.** |
| 8 | `is_renting` stays True at night in these files, so the old 00:00–04:00 closure filter from the first dataset does not apply. | Value counts by hour | All 24 hours kept. |
| 9 | Weather 2026 is **complete**: 1 Jan to 1 Dec 2026, no missing hours or values. | Missing-value check | No filling was needed. The code would carry a value forward for at most 3 hours (past values only) and mark it in `weather_imputed`. |
| 10 | Met Éireann gives wind in **knots**. | File legend | Kept in knots (`wind_speed` in the final file), the same as 2024 and 2025. |
| 11 | Column names differ between the team's years. | 2024, 2025 and 2026 CSVs | Team decision (22 Dec 2026): every year delivers one final CSV with the same 8 columns, in this order: `timestamp`, `total_available_bikes`, `stations_reporting`, `rain`, `wind_speed`, `temperature`, `is_weekend`, `is_irish_holiday`. Bikes rounded to whole numbers. |
| 12 | A station can have rentals disabled (`is_renting` False) while bikes are still parked there. | `is_renting` per report | Team decision: only bikes available **to rent** count, so such a station counts 0 bikes (same as 2025). In January to June 2026 this changed no hourly total. |
| 13 | A day starts at midnight in Dublin, not in UTC (in summer, 23:00 UTC is already the next day). | Clock change on 29 Mar 2026 | `is_weekend` and `is_irish_holiday` are taken from the `Europe/Dublin` local date. Irish holidays come from the `holidays` library: 1 Jan, 2 Feb, 17 Mar, 6 Apr, 4 May and 1 Jun 2026 (144 hours). |

## 3. Result

- **`Dublin_Bikes_Hourly_2026_final.csv`** (file for the team): 4,344 rows, 1 Jan to 30 Jun 2026, 8 columns, 296 hours with blank bikes.
- Intermediate files:
  - `Dublin_Bikes_City_Hourly_2026.csv`: 4,344 rows, 1 Jan to 30 Jun 2026.
  - `Dublin_Weather_Hourly_2026.csv`: 8,017 rows, 1 Jan to 1 Dec 2026.
  - `Dublin_Bikes_Weather_Hourly_2026.csv`: 4,344 rows, both joined.

## 4. Decided by the team (22 Dec 2026)

1. **Method:** mean per station per hour, then sum over stations (all three years).
2. **Target:** `total_available_bikes`, bikes available to rent across Dublin each hour.
3. **Complete hour:** at least 102 stations reported.
4. **Format:** the 8 columns of row 11, timestamps in UTC, wind in knots.
5. **Public holidays:** `is_irish_holiday` added to 2026.

## 5. Open points for the team

1. **Test period:** 2026 only covers January to June, with the 12-day gap in January and February. Should the test start on 6 February or on 1 March?
2. **Gaps for ARIMA/SARIMA:** leave blank and handle them in the model (SARIMAX accepts blank target values), or fill them with past-only methods and mark them?
