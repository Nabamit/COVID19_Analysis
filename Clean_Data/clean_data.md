# Clean Data

These three files were made from the raw data in the notebook [covid19_data_cleaning.ipynb](covid19_data_cleaning.ipynb). They are ready to use for analysis.

- **Raw data:** [raw_data.md](../Raw_Data/raw_data.md)
- **Period:** 22 January 2020 to 9 March 2023
- **Original source:** Johns Hopkins University (CSSE), licence CC BY 4.0

## Files

| No. | File | What it holds | Rows | Columns |
|---|---|---|---|---|
| 1 | [covid_country_daily_clean.csv](covid_country_daily_clean.csv) | Countries, day by day | 229,743 | 13 |
| 2 | [covid_us_state_daily_clean.csv](covid_us_state_daily_clean.csv) | US states, day by day | 66,294 | 10 |
| 3 | [covid_us_county_summary_clean.csv](covid_us_county_summary_clean.csv) | US counties, final totals | 3,342 | 10 |

---

## 1. Countries, day by day

One row for each country for each day.

**File:** [covid_country_daily_clean.csv](covid_country_daily_clean.csv)

**Shape:** 229,743 rows and 13 columns

**First 5 rows**

| country | iso3 | date | population | confirmed | deaths | recovered | new_cases | new_deaths | is_country | case_correction | death_correction | deaths_exceed_cases |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Afghanistan | AFG | 2020-01-22 | 38928341 | 0 | 0 | 0 |  |  | True | False | False | False |
| Afghanistan | AFG | 2020-01-23 | 38928341 | 0 | 0 | 0 | 0 | 0 | True | False | False | False |
| Afghanistan | AFG | 2020-01-24 | 38928341 | 0 | 0 | 0 | 0 | 0 | True | False | False | False |
| Afghanistan | AFG | 2020-01-25 | 38928341 | 0 | 0 | 0 | 0 | 0 | True | False | False | False |
| Afghanistan | AFG | 2020-01-26 | 38928341 | 0 | 0 | 0 | 0 | 0 | True | False | False | False |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `country` | Country name | Text | 0 |
| `iso3` | 3-letter country code | Text | 4,572 (Four of the rows that are not countries) |
| `date` | Date (year-month-day) | Date | 0 |
| `population` | Number of people | Number | 5,715 (The five rows that are not countries) |
| `confirmed` | Total confirmed cases up to that day | Number | 0 |
| `deaths` | Total deaths up to that day | Number | 0 |
| `recovered` | Total recovered people up to that day. Blank when not reported | Number | 123,551 (Not reported) |
| `new_cases` | New cases on that day | Number | 201 (First day has no day before it) |
| `new_deaths` | New deaths on that day | Number | 201 (First day has no day before it) |
| `is_country` | True for a real country. False for ships, Olympics and Antarctica | True/False | 0 |
| `case_correction` | True when the case total went down that day, so `new_cases` was set to 0 | True/False | 0 |
| `death_correction` | True when the death total went down that day, so `new_deaths` was set to 0 | True/False | 0 |
| `deaths_exceed_cases` | True when total deaths are higher than total cases (a reporting error) | True/False | 0 |

---

## 2. US states, day by day

One row for each US state or territory for each day.

**File:** [covid_us_state_daily_clean.csv](covid_us_state_daily_clean.csv)

**Shape:** 66,294 rows and 10 columns

**First 5 rows**

| state | area_type | date | population | confirmed | deaths | new_cases | new_deaths | case_correction | death_correction |
|---|---|---|---|---|---|---|---|---|---|
| Alabama | State or DC | 2020-01-22 | 4903185 | 0 | 0 |  |  | False | False |
| Alabama | State or DC | 2020-01-23 | 4903185 | 0 | 0 | 0 | 0 | False | False |
| Alabama | State or DC | 2020-01-24 | 4903185 | 0 | 0 | 0 | 0 | False | False |
| Alabama | State or DC | 2020-01-25 | 4903185 | 0 | 0 | 0 | 0 | False | False |
| Alabama | State or DC | 2020-01-26 | 4903185 | 0 | 0 | 0 | 0 | False | False |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `state` | State or territory name | Text | 0 |
| `area_type` | State or DC, Territory, or Cruise ship | Text | 0 |
| `date` | Date (year-month-day) | Date | 0 |
| `population` | Number of people | Number | 2,286 (Two cruise ships) |
| `confirmed` | Total confirmed cases up to that day | Number | 0 |
| `deaths` | Total deaths up to that day | Number | 0 |
| `new_cases` | New cases on that day | Number | 58 (First day has no day before it) |
| `new_deaths` | New deaths on that day | Number | 58 (First day has no day before it) |
| `case_correction` | True when the case total went down that day, so `new_cases` was set to 0 | True/False | 0 |
| `death_correction` | True when the death total went down that day, so `new_deaths` was set to 0 | True/False | 0 |

---

## 3. US counties, final totals

One row for each US county, with totals on the last day (9 March 2023).

**File:** [covid_us_county_summary_clean.csv](covid_us_county_summary_clean.csv)

**Shape:** 3,342 rows and 10 columns

**First 5 rows**

| uid | fips | county | state | latitude | longitude | population | confirmed | deaths | is_county |
|---|---|---|---|---|---|---|---|---|---|
| 84001001 | 01001 | Autauga | Alabama | 32.53952745 | -86.64408227 | 55869 | 19790 | 232 | True |
| 84001003 | 01003 | Baldwin | Alabama | 30.72774991 | -87.72207058 | 223234 | 69860 | 727 | True |
| 84001005 | 01005 | Barbour | Alabama | 31.868263 | -85.3871286 | 24686 | 7485 | 103 | True |
| 84001007 | 01007 | Bibb | Alabama | 32.99642064 | -87.12511459999996 | 22394 | 8091 | 109 | True |
| 84001009 | 01009 | Blount | Alabama | 33.98210918 | -86.56790593 | 57826 | 18704 | 261 | True |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `uid` | Unique number for each row | Text | 0 |
| `fips` | US county code, 5 digits | Text | 10 (Areas with no code) |
| `county` | County name | Text | 6 (Territories and ships) |
| `state` | State or territory name | Text | 0 |
| `latitude` | Map position | Number | 108 (Position was 0,0) |
| `longitude` | Map position | Number | 108 (Position was 0,0) |
| `population` | Number of people | Number | 115 (Not real counties) |
| `confirmed` | Total confirmed cases on 9 March 2023 | Number | 0 |
| `deaths` | Total deaths on 9 March 2023 | Number | 0 |
| `is_county` | True for a real county. False for rows such as "Unassigned" or "Out of state" | True/False | 0 |

---

## How the data was cleaned

1. **Changed the shape.** The raw files had one column for each day. Now there is one row for each place and day.
2. **Joined split countries.** Eight countries, such as China and Canada, were split into parts. The parts were added together.
3. **Added daily numbers.** New cases and new deaths were calculated from the running totals.
4. **Fixed days when totals went down.** The daily value was set to 0 and the day was marked with a flag.
5. **Made unreported recovered values blank.** The source stopped reporting them after 4 August 2021.
6. **Added population and country codes** from the Johns Hopkins lookup table.
7. **Made names clear.** For example, `Korea, South` became South Korea.
8. **Marked rows that are not countries or counties**, instead of deleting them.
9. **Fixed small US errors:** negative totals, missing zeros in county codes, and population or position saved as 0.

No values were guessed. Unknown values stay blank.

## Checks

- Every place has exactly one row for each day.
- There are no negative numbers in the case and death columns.
- World totals match the raw files: **676,570,149 cases and 6,881,802 deaths**.
- The state, county and country files give the same total for the United States.

## Tips for using the files

- For world totals, use every row. To compare countries, keep only rows where `is_country` is True.
- Use `recovered` only up to 4 August 2021.
- Use a 7-day average for charts, because fewer cases are reported at weekends.
- Read `fips` as text, so the first zero is not lost.
- In the county file, all 78 Puerto Rico areas show 0 deaths and 28 counties show 0 cases. Their numbers were reported in another row, so leave them out when comparing counties.

**Next step:** [covid19_data_analysis.ipynb](../Analysis/covid19_data_analysis.ipynb)
