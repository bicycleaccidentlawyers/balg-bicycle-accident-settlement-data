# Bicycle Accident Injury and Crash Dataset

Summary tables on **bicycle accident injuries and crashes in the United States**, built from public hospital, crash and city records. Published by [Bicycle Accident Lawyers Group](https://bicycleaccidentlawyers.com/).

The dataset covers 4,333,063 estimated emergency department visits for bicycle injuries (2015–2024), all 9,535 cyclists killed in US traffic crashes (2015–2024), 17,708 North Carolina bicycle crashes with researcher-coded crash types (2007–2025), and police crash records for cyclists in New York City, Chicago, Austin and Washington, DC.

Each file is one topic (for example "injuries by body part" or "cyclists killed by state") with counts, national estimates and shares. There are 27 topic files, plus the same data in one long CSV, JSON and Excel.

> This is a statistical base, not a case list. It holds no individual records, names, case descriptions or locations finer than a city. Links to the full public records are in [Sources](#sources).

## What the data shows

- **Broken bones lead.** Fractures are 24.2% of bicycle injuries treated in emergency departments, and the head is the most injured body part (15.9%).
- **Brain injury is the single most common injury.** Head injuries coded "internal organ injury" (brain injury other than concussion) account for 439,633 visits in ten years; 18.5% of those riders were admitted or transferred.
- **Crashes with a vehicle put more riders in hospital.** 17.2% of riders whose injury involved a motor vehicle were admitted or transferred, against 9.7% of the rest.
- **Deaths are up a third.** 1,103 cyclists were killed in 2024, against 829 in 2015 (+33%). The peak was 1,173 in 2023.
- **Overtaking crashes kill the most cyclists.** "Motorist overtaking bicyclist" is the crash group in 29.4% of cyclist deaths. One death in five (20.3%) involved a hit-and-run driver.
- **E-bike injuries involve vehicles more often.** A motor vehicle is mentioned in 32.4% of 2024 e-bike injuries, against 22.3% for bicycles that year.
- **Older riders are hurt worse.** 30.7% of injured riders aged 75 and over were admitted or transferred, against 4.1% of riders aged 5 to 9.

## Key facts

| | |
|---|---|
| Estimated emergency department visits, bicycle injuries (2015–2024) | 4,333,063 |
| Hospital records behind those estimates | 117,714 |
| Cyclists killed in US traffic crashes (2015–2024) | 9,535 |
| E-bike emergency department visits (2024 estimate) | 59,608 |
| North Carolina bicycle crashes with crash type (2007–2025) | 17,708 |
| New York City cyclist crash records (2012–2026) | 83,212 |
| Chicago cyclist crash records (2015–2026) | 20,043 |
| Topic files | 27 CSV files, plus long CSV, JSON and XLSX |
| Years covered | 2007 to 2026 (varies by source) |
| Snapshot | 30 November 2026 |
| Licence | Data: CC BY 4.0 |

## Headline figures

The most common bicycle injuries, United States, 2015–2024 (NEISS national estimates):

| Injury (body part: diagnosis) | Estimated ED visits 2015–2024 | Share admitted or transferred | Share with a motor vehicle |
|---|---:|---:|---:|
| Head: internal organ injury | 439,633 | 18.5% | 23.1% |
| Face: laceration | 213,395 | 3.0% | 11.7% |
| Wrist: fracture | 150,662 | 6.2% | 8.9% |
| Shoulder: fracture | 150,141 | 9.8% | 12.6% |
| Knee: contusion or abrasion | 130,157 | 1.6% | 26.4% |
| Lower arm: fracture | 126,662 | 10.3% | 5.4% |
| Head: concussion | 112,109 | 9.4% | 18.5% |
| Face: contusion or abrasion | 102,624 | 3.5% | 16.3% |

"Internal organ injury" to the head is how NEISS records a brain injury other than a concussion.

Cyclists killed in US traffic crashes (FARS):

| Year | Cyclists killed | Hit-and-run | In the dark | Urban |
|---|---:|---:|---:|---:|
| 2015 | 829 | 15.3% | 46.7% | 71.3% |
| 2016 | 853 | 19.6% | 44.7% | 74.1% |
| 2017 | 806 | 20.5% | 47.4% | 76.2% |
| 2018 | 871 | 19.2% | 49.9% | 79.6% |
| 2019 | 859 | 16.4% | 46.8% | 79.7% |
| 2020 | 948 | 21.1% | 45.4% | 80.1% |
| 2021 | 976 | 21.9% | 51.7% | 85.2% |
| 2022 | 1,117 | 23.8% | 50.8% | 82.9% |
| 2023 | 1,173 | 22.7% | 52.8% | 81.4% |
| 2024 | 1,103 | 20.4% | 51.0% | 79.5% |

Cyclists killed by state, 2015–2024: Florida 1,767, California 1,511, Texas 757. All states are in `data/fatalities-by-state.csv`.

## Files

| File | Contents |
|---|---|
| `data/injuries-by-year.csv` | Bicycle injuries treated in US emergency departments, by year, 2015-2024 (10 rows) |
| `data/injuries-by-body-part.csv` | Bicycle injuries by primary body part, 2015-2024 combined (25 rows) |
| `data/injuries-by-diagnosis.csv` | Bicycle injuries by primary diagnosis (top 20), 2015-2024 combined (20 rows) |
| `data/injuries-top-30-injuries.csv` | The 30 most common injuries (body part and diagnosis together), 2015-2024 combined (30 rows) |
| `data/injuries-by-age.csv` | Bicycle injuries by age group, 2015-2024 combined (11 rows) |
| `data/injuries-motor-vehicle-vs-no-vehicle.csv` | Bicycle injuries with and without a motor vehicle mentioned in the hospital narrative, 2015-2024 (2 rows) |
| `data/injuries-by-helmet-mention.csv` | Bicycle injuries by helmet mention in the hospital narrative, 2015-2024 (3 rows) |
| `data/injuries-other-breakdowns.csv` | Bicycle injuries by disposition, place of injury and sex, plus door and alcohol flags, 2015-2024 (26 rows) |
| `data/ebike-injuries.csv` | E-bike injuries treated in US emergency departments: 2024 (product code 5045) and 2021-2023 by keyword inside product code 3215 (4 rows) |
| `data/fatalities-by-year.csv` | Cyclists killed in US traffic crashes, by year, 2015-2024 (10 rows) |
| `data/fatalities-by-state.csv` | Cyclists killed by state, 2015-2024 (51 rows) |
| `data/fatalities-by-city.csv` | Cities with the most cyclists killed, 2015-2024 (28 rows) |
| `data/fatalities-by-crash-type.csv` | Cyclists killed by crash group and detailed crash type, 2015-2024 (48 rows) |
| `data/fatalities-by-crash-factor.csv` | Cyclists killed by location, light, road, time, age, sex, striking vehicle, hit-and-run, driver drinking, speeding, impact point and helmet use, 2015-2024 (101 rows) |
| `data/north-carolina-crashes-by-crash-type.csv` | North Carolina police-reported bicycle crashes by crash group and detailed crash type, with cyclist injury severity, 2007-2025 (62 rows) |
| `data/north-carolina-crashes-by-factor.csv` | North Carolina bicycle crashes by year, location, hit-and-run, light, road, vehicle, cyclist and traffic control, with cyclist injury severity, 2007-2025 (96 rows) |
| `data/north-carolina-crashes-by-place-and-hour.csv` | North Carolina bicycle crashes by cyclist injury severity, hour, county and city, 2007-2025 (60 rows) |
| `data/nyc-cyclists-by-year.csv` | New York City: cyclists in police-reported crashes by year and outcome, 2012-2026 (15 rows) |
| `data/nyc-cyclist-details.csv` | New York City: cyclists in police-reported crashes by injured body area, complaint, age, safety equipment, sex and emotional status (62 rows) |
| `data/nyc-crash-factors.csv` | New York City: crashes with a cyclist injured or killed, by contributing factor and vehicle type of vehicle 1, April 2016 onward (37 rows) |
| `data/nyc-crashes-by-borough-and-year.csv` | New York City: crashes with a cyclist injured or killed, by borough and year, April 2016 onward (60 rows) |
| `data/chicago-cyclists-by-year.csv` | Chicago: cyclists in police-reported crashes by year and injury severity, 2015-2026 (12 rows) |
| `data/chicago-cyclist-details.csv` | Chicago: cyclists in police-reported crashes by action, age, safety equipment, location, visibility and sex (46 rows) |
| `data/chicago-crash-factors.csv` | Chicago: crashes typed as pedalcyclist, by primary cause, hit-and-run, trafficway, light condition and hour (68 rows) |
| `data/austin-bicycle-crashes-by-year.csv` | Austin, Texas: crashes involving a bicycle, by year, 2010-2026 (17 rows) |
| `data/washington-dc-bicycle-crashes.csv` | Washington, DC: crashes involving a bicycle, all years in the file (4 rows) |
| `data/national-crash-estimates-2021.csv` | National estimates of cyclists in police-reported crashes, 2021, by crash group, location, position, direction, light, age and hit-and-run (51 rows) |
| `data/all-figures-long.csv` | Every figure above in one long table: file, source, breakdown, category, measure, value (4,778 rows) |
| `data/bicycle-accident-dataset.json` | All tables as JSON, keyed by file name |
| `data/bicycle-accident-dataset.xlsx` | All tables as an Excel workbook, one sheet per table, with a read-me and source sheet |
| `data/summary-stats.json` | Snapshot date, totals by source, headline figures |
| `data/sources.csv` | Every source checked, with what is and is not included |
| `docs/REPRODUCE.md` | Download addresses, filters and coding rules, so the figures can be re-run |
| `datapackage.json` | Machine-readable schema (Frictionless Data Package) |
| `CITATION.cff` | Citation metadata for GitHub's "Cite this repository" button |
| `CHANGELOG.md` | Release history |
| `LICENSE` | Licence terms for the data |

File names start with the source: `injuries-` and `ebike-` (NEISS hospital data), `fatalities-` (FARS), `north-carolina-`, `nyc-`, `chicago-`, `austin-`, `washington-dc-` (police crash records) and `national-crash-estimates-` (CRSS).

## Data dictionary

Files with one table use the table's own key as the first column (for example `year`, `state` or `body_part`). Files that combine several small tables use two key columns:

| Field | Meaning |
|---|---|
| `breakdown` | The variable the rows are split by (for example "Light condition" or "Cyclist age") |
| `category` | The value of that variable (for example "Dark - lighted" or "25-34") |

Common measure columns:

| Field | Meaning |
|---|---|
| `cases_in_sample` | NEISS hospital records behind the estimate |
| `national_estimate` | Estimated US emergency department visits (sum of NEISS national weights) |
| `*_est` | A national estimate for a subgroup (NEISS or CRSS) |
| `motor_vehicle_mentioned_est` | Visits where the hospital narrative mentions a car, truck, bus or other motor vehicle |
| `admitted_or_transferred_est` | Visits where the rider was admitted or transferred to another hospital |
| `deaths_in_sample` | Sample records where the rider died (not weighted) |
| `cyclists_killed` | Cyclists who died within 30 days of a traffic crash (FARS), or as reported by the city |
| `killed`, `serious_injury`, `minor_injury`, `possible_injury`, `no_injury` | Cyclist injury on the police KABCO scale (K, A, B, C, O) |
| `*_share` | A share between 0 and 1. `share` is the share of the total within the same breakdown |
| `killed_or_seriously_injured_share` | Killed plus serious injury, divided by crashes |

Every column of every file is described in `datapackage.json`.

## Coverage by source

| Source | Records | Period | What is included |
|---|---:|---|---|
| CPSC National Electronic Injury Surveillance System (NEISS) | 117,714 hospital records, 4,333,063 estimated visits | 2015–2024 | Bicycle and mountain bike injuries by year, body part, diagnosis, top 30 injuries, age, sex, place, disposition, motor vehicle and helmet mention. E-bikes for 2024, plus a keyword count for 2021–2023 |
| NHTSA Fatality Analysis Reporting System (FARS) | 9,535 cyclists killed | 2015–2024 | Year, state, city, crash group and type, location, light, road class, time, age, sex, striking vehicle, hit-and-run, driver drinking, speeding, impact point, helmet, alcohol |
| North Carolina DOT non-motorist crashes | 17,708 crashes | 2007–2025 | Crash group and type with cyclist injury severity, and 13 crash factors, counties and cities |
| New York City Open Data | 83,212 cyclist records | 2012–2026 | Cyclists injured and killed by year, injured body area, complaint, age, safety equipment, contributing factor, vehicle type, borough |
| Chicago Data Portal | 20,043 cyclist records | 2015–2026 | Injury severity by year, cyclist action, age, safety equipment, primary cause, hit-and-run, trafficway, light, hour |
| City of Austin Open Data | 4,373 crashes | 2010–2026 | Crashes, deaths and serious injuries by year |
| DC GIS, Crashes in DC | 7,872 crashes | All years in the file | Totals only |
| NHTSA Crash Report Sampling System (CRSS) | 1,820 sampled cyclists, 45,842 estimated | 2021 | National estimates by crash group, location, position, direction, light, age, hit-and-run |

## What is not included

| Not included | Why |
|---|---|
| California (TIMS / CCRS), Texas (CRIS) and other state crash systems | Need an account or an interactive query tool |
| San Francisco, Boston, Seattle and Los Angeles crash records | Automated requests failed, or bicycle crashes are not flagged in the public file |
| CRSS national estimates for 2020, 2022, 2023 and 2024 | Not yet processed; only 2021 is in this release |
| Hospital discharge and trauma registry data (HCUP, NTDB) | Paid or restricted |
| Settlement and verdict amounts for bicycle cases | No open dataset exists |
| Row-level records | This release publishes summary tables only |

The full list, with addresses, is in `data/sources.csv`.

## Sources

All figures are computed from records published by these bodies:

- **CPSC National Electronic Injury Surveillance System (NEISS), 2015-2024**: https://www.cpsc.gov/Research--Statistics/NEISS-Injury-Data
- **NHTSA Fatality Analysis Reporting System (FARS), 2015-2024**: https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars
- **NCDOT Non-Motorist Crashes (pedestrian and bicyclist crash data), 2007-2025**: https://services.arcgis.com/NuWFvHYDMVmmxMeM/arcgis/rest/services/NCDOT_NonMotoristCrashes/FeatureServer/0
- **NYC Open Data, Motor Vehicle Collisions - Person and Crashes**: https://data.cityofnewyork.us/d/f55k-p6yu
- **Chicago Data Portal, Traffic Crashes - People and Crashes**: https://data.cityofchicago.org/d/u6pd-qa9d
- **City of Austin Open Data, crash report data**: https://data.austintexas.gov/d/y2wy-tgr5
- **DC GIS, Crashes in DC**: https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Public_Safety_WebMercator/MapServer/24
- **NHTSA Crash Report Sampling System (CRSS), 2021**: https://www.nhtsa.gov/crash-data-systems/crash-report-sampling-system

## Methodology

- **Bicycle injuries.** NEISS records with product code 5040 (bicycles) or 5033 (mountain or all-terrain bicycles) in any product field. National estimates are the sum of NEISS sample weights. Body part and diagnosis are the primary ones recorded.
- **E-bikes.** NEISS product code 5045 exists from 2024. For 2021–2023, e-bike cases were counted by keyword inside product code 3215 (mopeds and power-assisted cycles); those counts are not comparable with 2024.
- **Motor vehicle and helmet flags.** NEISS has no motor vehicle or helmet field. These flags come from keyword rules applied to the hospital narrative. They were not validated by hand.
- **Fatalities.** FARS person records with person type bicyclist or other cyclist (6 or 7) and fatal injury, joined to the crash, vehicle, crash-type and safety-equipment files.
- **Crash types.** FARS, CRSS and North Carolina use the pedestrian and bicycle crash typing method (PBCAT), coded by analysts from the police report.
- **City data.** New York City and Chicago figures are aggregate queries on the cities' open crash tables, filtered to cyclists. Austin and DC are totals from one query each.
- **Shares** are computed from the unrounded counts in each table and rounded to four decimals.
- **Reproducible.** Addresses, filters and coding rules are in [`docs/REPRODUCE.md`](docs/REPRODUCE.md).
- **Checks against published figures.** Yearly cyclist deaths match NHTSA's published totals for every year 2015–2024. The 2024 e-bike estimate (59,608) is within 1% of the 59,200 CPSC figure.

## Limitations

- **Estimates, not counts.** NEISS figures are national estimates from a sample of about 100 hospitals. CPSC treats an estimate as potentially unstable when it rests on fewer than 20 sample cases, is under 1,200, or has a coefficient of variation above 33%. Check `cases_in_sample` before quoting small categories.
- **Narrative flags.** Motor vehicle and helmet flags depend on what the hospital wrote. A missing mention does not mean no vehicle or no helmet. "Motor vehicle mentioned" also includes collisions with parked vehicles. Staff note helmet use more often after a head injury, so the helmet tables cannot measure how well helmets work.
- **Emergency visits only.** Riders treated only at urgent care, a doctor's office or not at all are not in NEISS.
- **Police data misses crashes.** Crashes without a motor vehicle are rarely reported to police, so crash files undercount falls and solo crashes.
- **Different definitions.** NEISS counts all bicycle-related visits, including those off the road. Other published totals (for example "riding injuries") use narrower definitions and are lower.
- **City files change.** City crash tables are updated continuously. 2026 is a part year. Chicago's 2015–2016 data is partial because electronic reporting was being phased in.
- **No case values.** None of the sources records compensation, medical bills or legal outcomes.

## Using the data

```python
import pandas as pd

inj = pd.read_csv("data/injuries-top-30-injuries.csv")
print(inj.sort_values("national_estimate", ascending=False).head(10))

f = pd.read_csv("data/fatalities-by-crash-factor.csv")
print(f[f.breakdown == "Light condition"])
```

## How to cite

Bicycle Accident Lawyers Group, *Bicycle Accident Injury and Crash Dataset*, 30 November 2026 snapshot. https://bicycleaccidentlawyers.com/

```bibtex
@misc{balg2026bicycledataset,
  author = {{Bicycle Accident Lawyers Group}},
  title  = {Bicycle Accident Injury and Crash Dataset},
  year   = {2026},
  note   = {30 November 2026 snapshot},
  url    = {https://bicycleaccidentlawyers.com/}
}
```

## Licence

The data in this repository is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use and adapt it, including commercially, if you credit Bicycle Accident Lawyers Group and link to https://bicycleaccidentlawyers.com/. The underlying records are published by the bodies listed in Sources.

## Disclaimer

This data is general information, not legal or medical advice. Injury statistics do not predict the outcome or value of any individual claim. Talk to a licensed attorney about your own case.

## About

[Bicycle Accident Lawyers Group](https://bicycleaccidentlawyers.com/) publishes research on bicycle crashes and cyclist injuries.
