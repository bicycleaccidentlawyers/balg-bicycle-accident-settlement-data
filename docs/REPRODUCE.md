# How the figures were produced

Every number in this repository comes from public records. This page records the download addresses, filters and coding rules used for the 30 November 2026 snapshot, so anyone can re-run them.

Counts were computed from the full source files and then aggregated. NEISS estimates are rounded to whole visits in each table, so a breakdown can differ from the total by a few visits.

## 1. CPSC NEISS (emergency department injuries)

Files: one tab-delimited file per year, 2015–2024.

- `https://www.cpsc.gov/cgibin/NEISSQuery/Data/Archived%20Data/{year}/neiss{year}.tsv`
- Query tool and documentation: https://www.cpsc.gov/Research--Statistics/NEISS-Injury-Data
- Coding manual (body part, diagnosis, disposition and location codes): https://www.cpsc.gov/s3fs-public/January-2021-NT-CPSC-only-NEISS-Coding-Manual.pdf
- Fields used: `Treatment_Date`, `Age`, `Sex`, `Body_Part`, `Diagnosis`, `Disposition`, `Location`, `Product_1`, `Product_2`, `Product_3`, `Alcohol`, `Narrative_1`, `Weight`

The server may refuse `HEAD` requests; a normal `GET` works.

Filters and definitions:

| Item | Rule |
|---|---|
| Bicycle case | `5040` (bicycles and accessories) or `5033` (mountain or all-terrain bicycles) in any of `Product_1`–`Product_3` → 117,714 records |
| Mountain bike | `5033` in any product field |
| E-bike, 2024 | `5045` in any product field (the code starts in 2024) |
| E-bike, 2021–2023 | product `3215` (mopeds and power-assisted cycles) and the narrative mentions an e-bike or electric bicycle |
| National estimate | Sum of `Weight` |
| Admitted or transferred | `Disposition` 4 (treated and admitted) or 2 (treated and transferred) |
| Death in sample | `Disposition` 8 |
| Head injury | `Body_Part` 75 |
| Fracture | `Diagnosis` 57 |
| Concussion | `Diagnosis` 52 |
| Brain injury other than concussion | `Body_Part` 75 and `Diagnosis` 62 (internal organ injury) |
| Age | `Age` above 200 is months (under 2 years) |
| Alcohol | `Alcohol` = 1 (field recorded from 2019) |

Narrative keyword rules (upper-case, whole words):

| Flag | Rule |
|---|---|
| Motor vehicle mentioned | `CAR`, `CARS`, `TRUCK`, `SUV`, `VAN`, `BUS`, `MVC`, `MVA`, `MOTOR VEHICLE`, `VEHICLE`, `AUTOMOBILE`, `AUTO`, `TAXI`, `PICKUP`, `MINIVAN`, `JEEP` |
| Helmet worn noted | `HELMET` without a negation |
| No helmet noted | `HELMET` with a negation (for example `NO HELMET`, `NOT WEARING A HELMET`, `WITHOUT HELMET`) |
| Door | `DOOR` (possible dooring) |

These rules were not checked by hand. Expect some false matches (for example a rider hit by a car door is also flagged as a motor vehicle case).

## 2. NHTSA FARS (cyclists killed)

Files: national CSV archive per year, 2015–2024.

- `https://static.nhtsa.gov/nhtsa/downloads/FARS/{year}/National/FARS{year}NationalCSV.zip`
- Analytical manual: https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars

Steps:

1. `person.csv`: keep `PER_TYP` 6 (bicyclist) or 7 (other cyclist) with `INJ_SEV` 4 (fatal) → 9,535 cyclists.
2. Join `accident.csv` on `ST_CASE` for state, city, light condition, rural or urban, relation to junction, road class, hour, day of week and month.
3. Join `pbtype.csv` on `ST_CASE` and `PER_NO` for crash group, crash type, crash location, cyclist position and cyclist direction.
4. Join `vehicle.csv` on `ST_CASE` and the cyclist's `STR_VEH` (the vehicle that struck the cyclist) for body type, hit-and-run, driver drinking, speeding and impact point.
5. Join `safetyeq.csv` for helmet use (from 2017); 2015–2016 use the safety equipment fields in the person file.
6. Labels are taken from the `*NAME` columns in the files and grouped where the wording changed between years.

"Dark conditions" means light condition recorded as dark (lighted, not lighted or unknown lighting).

## 3. NHTSA CRSS (national estimates of police-reported crashes)

- `https://static.nhtsa.gov/nhtsa/downloads/CRSS/2021/CRSS2021CSV.zip`
- Person records with `PER_TYP` 6 or 7, weighted by `WEIGHT` (1,820 sampled cyclists). Crash typing from `pbtype.csv`.
- Only 2021 is included in this release.

## 4. North Carolina non-motorist crashes

- Service: `https://services.arcgis.com/NuWFvHYDMVmmxMeM/arcgis/rest/services/NCDOT_NonMotoristCrashes/FeatureServer/0`
- Filter: `NM_Type = 'Bicyclist'` → 17,708 records, 2007–2025 (paged 2,000 rows at a time).
- Fields used include `CrashTypGr` (crash group), `CrashType`, `NM_Inj` (cyclist injury, KABCO), `NM_Pos`, `BikeDir`, `HitRun`, and the light, area, speed limit, vehicle, age, sex, ambulance and traffic control fields.
- Spelling variants of the same label were merged.

## 5. New York City

- Persons: `https://data.cityofnewyork.us/resource/f55k-p6yu.json`, filtered to `person_type = 'Bicyclist'`. Fields: `crash_date`, `person_injury`, `bodily_injury`, `complaint`, `emotional_status`, `safety_equipment`, `person_age`, `person_sex`.
- Crashes: `https://data.cityofnewyork.us/resource/h9gi-nx95.json`, filtered to `number_of_cyclist_injured > 0 OR number_of_cyclist_killed > 0` and `crash_date >= '2016-04-01'`. Fields: `contributing_factor_vehicle_1`, `vehicle_type_code1`, `borough`.
- "Unspecified" outcomes appear in the person table only from 2016.

## 6. Chicago

- People: `https://data.cityofchicago.org/resource/u6pd-qa9d.json`, filtered to `person_type = 'BICYCLE'`. Fields: `injury_classification`, `age`, `sex`, `pedpedal_action`, `pedpedal_location`, `pedpedal_visibility`, `safety_equipment`, `crash_date`.
- Crashes: `https://data.cityofchicago.org/resource/85ca-t3if.json`, filtered to `first_crash_type = 'PEDALCYCLIST'`. Fields: `prim_contributory_cause`, `injuries_total`, `injuries_fatal`, `hit_and_run_i`, `trafficway_type`, `intersection_related_i`, `lighting_condition`, `crash_hour`.

## 7. Austin and Washington, DC

- Austin: `https://data.austintexas.gov/resource/y2wy-tgr5.json`, filtered to `units_involved like '%Bicycle%'`, grouped by crash year, with the bicycle death and serious injury counts and the total injury count.
- DC: `https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Public_Safety_WebMercator/MapServer/24`, filtered to `TOTAL_BICYCLES > 0`, summing `FATAL_BICYCLIST`, `MAJORINJURIES_BICYCLIST` and `MINORINJURIES_BICYCLIST`. The date range of the file was not confirmed.

## Checks run on this snapshot

- FARS: cyclists killed per year match NHTSA's published totals (829, 853, 806, 871, 859, 948, 976, 1,117, 1,173, 1,103). Every FARS breakdown adds up to 9,535.
- NEISS: yearly estimates add up to the all-years total within rounding; body part and age breakdowns do too. The diagnosis file lists the 20 most common diagnoses (over 99.9% of visits).
- NEISS e-bikes 2024: 59,608, against 59,200 published by CPSC.
- North Carolina: yearly counts and crash groups both add up to 17,708.
- NEISS 2022: 405,545 bicycle-coded visits, against about 383,700 bicycle riding injuries in CPSC's own report. The difference is definitional: this dataset counts every visit coded to a bicycle product, including injuries not while riding.
