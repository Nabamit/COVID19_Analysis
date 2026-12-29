# Raw Data

This project uses five files from **Johns Hopkins University (CSSE)**. The files are not copied here, because they are large and always available at the source. This page gives the links and explains each file.

- **Source:** [Johns Hopkins CSSE COVID-19 Data Repository](https://github.com/CSSEGISandData/COVID-19)
- **Period:** 22 January 2020 to 9 March 2023 (1,143 days)
- **Licence:** [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

## Links to the data

| No. | Dataset | Rows | Columns | See it | Get it |
|---|---|---|---|---|---|
| 1 | Confirmed cases: all countries | 289 | 1,147 | [View](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv) | [Download](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv) |
| 2 | Deaths: all countries | 289 | 1,147 | [View](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv) | [Download](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv) |
| 3 | Recovered: all countries | 274 | 1,147 | [View](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_recovered_global.csv) | [Download](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_recovered_global.csv) |
| 4 | Confirmed cases: US counties | 3,342 | 1,154 | [View](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_US.csv) | [Download](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_US.csv) |
| 5 | Deaths: US counties | 3,342 | 1,155 | [View](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv) | [Download](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_US.csv) |

**Helper file:** the cleaning notebook also uses a small [lookup table](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/UID_ISO_FIPS_LookUp_Table.csv) from the same source. It adds population and country codes to the country data. It has 4,321 rows and 12 columns.

---

## 1. Confirmed cases: all countries

Total confirmed cases for every country, for every day.

**File:** `time_series_covid19_confirmed_global.csv`

**Shape:** 289 rows and 1,147 columns (4 description columns and 1,143 date columns)

**First 5 rows** (the middle date columns are hidden)

| Province/State | Country/Region | Lat | Long | 1/22/20 | 1/23/20 | 1/24/20 | ... | 3/8/23 | 3/9/23 |
|---|---|---|---|---|---|---|---|---|---|
|  | Afghanistan | 33.93911 | 67.709953 | 0 | 0 | 0 | ... | 209451 | 209451 |
|  | Albania | 41.1533 | 20.1683 | 0 | 0 | 0 | ... | 334443 | 334457 |
|  | Algeria | 28.0339 | 1.6596 | 0 | 0 | 0 | ... | 271494 | 271496 |
|  | Andorra | 42.5063 | 1.5218 | 0 | 0 | 0 | ... | 47890 | 47890 |
|  | Angola | -11.2027 | 17.8739 | 0 | 0 | 0 | ... | 105288 | 105288 |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `Province/State` | Province or state. Blank when the country is reported as one row | Text | 198 |
| `Country/Region` | Country name | Text | 0 |
| `Lat` | Latitude (map position) | Number | 2 |
| `Long` | Longitude (map position) | Number | 2 |
| `1/22/20` to `3/9/23` | One column for each day. Total confirmed cases **up to that day** | Number | 0 |

---

## 2. Deaths: all countries

Total deaths for every country, for every day.

**File:** `time_series_covid19_deaths_global.csv`

**Shape:** 289 rows and 1,147 columns (4 description columns and 1,143 date columns)

**First 5 rows** (the middle date columns are hidden)

| Province/State | Country/Region | Lat | Long | 1/22/20 | 1/23/20 | 1/24/20 | ... | 3/8/23 | 3/9/23 |
|---|---|---|---|---|---|---|---|---|---|
|  | Afghanistan | 33.93911 | 67.709953 | 0 | 0 | 0 | ... | 7896 | 7896 |
|  | Albania | 41.1533 | 20.1683 | 0 | 0 | 0 | ... | 3598 | 3598 |
|  | Algeria | 28.0339 | 1.6596 | 0 | 0 | 0 | ... | 6881 | 6881 |
|  | Andorra | 42.5063 | 1.5218 | 0 | 0 | 0 | ... | 165 | 165 |
|  | Angola | -11.2027 | 17.8739 | 0 | 0 | 0 | ... | 1933 | 1933 |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `Province/State` | Province or state. Blank when the country is reported as one row | Text | 198 |
| `Country/Region` | Country name | Text | 0 |
| `Lat` | Latitude (map position) | Number | 2 |
| `Long` | Longitude (map position) | Number | 2 |
| `1/22/20` to `3/9/23` | One column for each day. Total deaths **up to that day** | Number | 0 |

---

## 3. Recovered: all countries

Total recovered people for every country, for every day. The source stopped reporting this after 4 August 2021, so later values are 0 (or -1 on eight days for the United Kingdom).

**File:** `time_series_covid19_recovered_global.csv`

**Shape:** 274 rows and 1,147 columns (4 description columns and 1,143 date columns)

**First 5 rows** (the middle date columns are hidden)

| Province/State | Country/Region | Lat | Long | 1/22/20 | 1/23/20 | 1/24/20 | ... | 3/8/23 | 3/9/23 |
|---|---|---|---|---|---|---|---|---|---|
|  | Afghanistan | 33.93911 | 67.709953 | 0 | 0 | 0 | ... | 0 | 0 |
|  | Albania | 41.1533 | 20.1683 | 0 | 0 | 0 | ... | 0 | 0 |
|  | Algeria | 28.0339 | 1.6596 | 0 | 0 | 0 | ... | 0 | 0 |
|  | Andorra | 42.5063 | 1.5218 | 0 | 0 | 0 | ... | 0 | 0 |
|  | Angola | -11.2027 | 17.8739 | 0 | 0 | 0 | ... | 0 | 0 |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `Province/State` | Province or state. Blank when the country is reported as one row | Text | 199 |
| `Country/Region` | Country name | Text | 0 |
| `Lat` | Latitude (map position) | Number | 1 |
| `Long` | Longitude (map position) | Number | 1 |
| `1/22/20` to `3/9/23` | One column for each day. Total recovered people **up to that day** | Number | 0 |

---

## 4. Confirmed cases: US counties

Total confirmed cases for every US county, for every day.

**File:** `time_series_covid19_confirmed_US.csv`

**Shape:** 3,342 rows and 1,154 columns (11 description columns and 1,143 date columns)

**First 5 rows** (the middle date columns are hidden)

| UID | iso2 | iso3 | code3 | FIPS | Admin2 | Province_State | Country_Region | Lat | Long_ | Combined_Key | 1/22/20 | 1/23/20 | 1/24/20 | ... | 3/8/23 | 3/9/23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 84001001 | US | USA | 840 | 1001.0 | Autauga | Alabama | US | 32.53952745 | -86.64408227 | Autauga, Alabama, US | 0 | 0 | 0 | ... | 19790 | 19790 |
| 84001003 | US | USA | 840 | 1003.0 | Baldwin | Alabama | US | 30.72774991 | -87.72207058 | Baldwin, Alabama, US | 0 | 0 | 0 | ... | 69860 | 69860 |
| 84001005 | US | USA | 840 | 1005.0 | Barbour | Alabama | US | 31.868263 | -85.3871286 | Barbour, Alabama, US | 0 | 0 | 0 | ... | 7485 | 7485 |
| 84001007 | US | USA | 840 | 1007.0 | Bibb | Alabama | US | 32.99642064 | -87.1251146 | Bibb, Alabama, US | 0 | 0 | 0 | ... | 8091 | 8091 |
| 84001009 | US | USA | 840 | 1009.0 | Blount | Alabama | US | 33.98210918 | -86.56790593 | Blount, Alabama, US | 0 | 0 | 0 | ... | 18704 | 18704 |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `UID` | Unique number for each row | Number | 0 |
| `iso2` | 2-letter country or territory code | Text | 0 |
| `iso3` | 3-letter country or territory code | Text | 0 |
| `code3` | Country or territory number code | Number | 0 |
| `FIPS` | US county code | Number | 10 |
| `Admin2` | County name | Text | 6 |
| `Province_State` | State or territory name | Text | 0 |
| `Country_Region` | Country name (always US) | Text | 0 |
| `Lat` | Latitude (map position) | Number | 0 |
| `Long_` | Longitude (map position) | Number | 0 |
| `Combined_Key` | County, state and country together | Text | 0 |
| `1/22/20` to `3/9/23` | One column for each day. Total confirmed cases **up to that day** | Number | 0 |

---

## 5. Deaths: US counties

Total deaths for every US county, for every day. This is the only file with population.

**File:** `time_series_covid19_deaths_US.csv`

**Shape:** 3,342 rows and 1,155 columns (12 description columns and 1,143 date columns)

**First 5 rows** (the middle date columns are hidden)

| UID | iso2 | iso3 | code3 | FIPS | Admin2 | Province_State | Country_Region | Lat | Long_ | Combined_Key | Population | 1/22/20 | 1/23/20 | 1/24/20 | ... | 3/8/23 | 3/9/23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 84001001 | US | USA | 840 | 1001.0 | Autauga | Alabama | US | 32.53952745 | -86.64408227 | Autauga, Alabama, US | 55869 | 0 | 0 | 0 | ... | 232 | 232 |
| 84001003 | US | USA | 840 | 1003.0 | Baldwin | Alabama | US | 30.72774991 | -87.72207058 | Baldwin, Alabama, US | 223234 | 0 | 0 | 0 | ... | 727 | 727 |
| 84001005 | US | USA | 840 | 1005.0 | Barbour | Alabama | US | 31.868263 | -85.3871286 | Barbour, Alabama, US | 24686 | 0 | 0 | 0 | ... | 103 | 103 |
| 84001007 | US | USA | 840 | 1007.0 | Bibb | Alabama | US | 32.99642064 | -87.1251146 | Bibb, Alabama, US | 22394 | 0 | 0 | 0 | ... | 109 | 109 |
| 84001009 | US | USA | 840 | 1009.0 | Blount | Alabama | US | 33.98210918 | -86.56790593 | Blount, Alabama, US | 57826 | 0 | 0 | 0 | ... | 261 | 261 |

**Columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `UID` | Unique number for each row | Number | 0 |
| `iso2` | 2-letter country or territory code | Text | 0 |
| `iso3` | 3-letter country or territory code | Text | 0 |
| `code3` | Country or territory number code | Number | 0 |
| `FIPS` | US county code | Number | 10 |
| `Admin2` | County name | Text | 6 |
| `Province_State` | State or territory name | Text | 0 |
| `Country_Region` | Country name (always US) | Text | 0 |
| `Lat` | Latitude (map position) | Number | 0 |
| `Long_` | Longitude (map position) | Number | 0 |
| `Combined_Key` | County, state and country together | Text | 0 |
| `Population` | Number of people | Number | 0 |
| `1/22/20` to `3/9/23` | One column for each day. Total deaths **up to that day** | Number | 0 |

---

## Problems found in the raw data

| Problem | What was found |
|---|---|
| One column for each day | 1,143 date columns in every file |
| Running totals | No daily numbers |
| Totals that go down | Countries corrected earlier mistakes |
| Negative totals | A few rows in the recovered file and in the two US files |
| Recovered data stops | No real numbers after 4 August 2021 |
| Countries split into parts | 8 countries, for example China has 34 rows |
| Rows that are not countries | 5 names: two cruise ships, two Olympics and Antarctica |
| US rows with population 0 | 115 rows |

All of these are handled in the cleaning notebook: [covid19_data_cleaning.ipynb](../Clean_Data/covid19_data_cleaning.ipynb)
