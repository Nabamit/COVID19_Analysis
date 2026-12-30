# COVID-19 Data Analysis

This project studies how COVID-19 spread around the world from January 2020 to March 2023. It starts with raw data from Johns Hopkins University, cleans it, analyses it with Python, and answers five simple questions.

**Tools:** Python, pandas, NumPy, matplotlib, Plotly, SciPy, Kaggle Notebooks

**Live dashboard:** [Open the interactive dashboard](https://nabamit.github.io/COVID19_Analysis/Dashboard/dashboard.html)

## Main results

- The world recorded **676.6 million cases** and **6.88 million deaths**.
- Cases peaked in **January 2022**, but deaths peaked a year earlier, in **January 2021**.
- Deaths per 100 recorded cases fell from **2.27 in 2020** to **0.33 in 2022**.
- **Peru** had the most deaths for its size: 6,658 per million people.
- In India, the Delta wave had about **267,000 deaths** and the Omicron wave about **42,000**.

![New cases and deaths in the world](images/world_waves.png)

## Questions

1. How many cases and deaths were recorded, and when did the waves peak?
2. Which countries had the most cases, the most deaths and the highest fatality rate?
3. How did India's Delta and Omicron waves compare?
4. How long after cases do deaths follow?
5. Which US states had the highest death rates?

## File structure

```
COVID19_Analysis/
├── README.md                              Main page (you are here)
├── Raw_Data/
│   └── raw_data.md                        Links to the five raw datasets and what they contain
├── Clean_Data/
│   ├── clean_data.md                      What the clean files contain
│   ├── covid19_data_cleaning.ipynb        Cleaning notebook
│   ├── covid_country_daily_clean.csv      Countries, day by day
│   ├── covid_us_state_daily_clean.csv     US states, day by day
│   └── covid_us_county_summary_clean.csv  US counties, final totals
├── Analysis/
│   ├── analyze_data.md                    Tests used and what they showed
│   └── covid19_data_analysis.ipynb        Analysis notebook
├── Dashboard/
│   ├── dashboard.md                       What is in this folder and how to open it
│   ├── covid_analysis.ipynb               Full story: explanations, data checks and charts
│   ├── dashboard.html                     Interactive dashboard with slicers
│   ├── dashboard_data.js                  Numbers used by the dashboard
│   └── outputs/                           Every chart as PNG and HTML
├── Report/
│   └── covid19_report.pdf                 Full report
└── images/                                Charts used on this page
```

## Step by step

### Step 1. Get the raw data

**Where:** [Raw_Data/raw_data.md](Raw_Data/raw_data.md)

The data comes from the [Johns Hopkins CSSE COVID-19 repository](https://github.com/CSSEGISandData/COVID-19). There are five files: confirmed cases, deaths and recovered people for all countries, and confirmed cases and deaths for US counties. Each file has one column for each of the 1,143 days.

### Step 2. Clean the data

**Where:** [Clean_Data/covid19_data_cleaning.ipynb](Clean_Data/covid19_data_cleaning.ipynb) | **Details:** [Clean_Data/clean_data.md](Clean_Data/clean_data.md)

| Problem | What was done |
|---|---|
| One column for each day | Changed to one row for each place and day |
| Only running totals | Added new cases and new deaths for each day |
| Totals that went down after a correction | Set the daily value to 0 and marked the day |
| Recovered data stopped after 4 August 2021 | Made later values blank |
| Countries split into provinces | Added the parts together |
| No population for countries | Added it from a Johns Hopkins lookup table |

The clean totals match the raw data exactly.

### Step 3. Analyse the data

**Where:** [Analysis/covid19_data_analysis.ipynb](Analysis/covid19_data_analysis.ipynb) | **Details:** [Analysis/analyze_data.md](Analysis/analyze_data.md)

The analysis looks at one column at a time, then two together, then three or more. It also studies India, the delay between cases and deaths, and US states. Five hypothesis tests check the main results.

### Step 4. Open the dashboard

**Where:** [Dashboard/dashboard.html](Dashboard/dashboard.html) | **Details:** [Dashboard/dashboard.md](Dashboard/dashboard.md)

The dashboard fits on one screen and has three pages: World, United States, and Waves and delay. Slicers change the measure, date, continent, country and state. [Open it here](https://nabamit.github.io/COVID19_Analysis/Dashboard/dashboard.html). The notebook [covid_analysis.ipynb](Dashboard/covid_analysis.ipynb) checks the data and makes every chart.

![World map of COVID-19 cases per million people](Dashboard/outputs/06_world_map.png)

### Step 5. Read the report

**Where:** [Report/covid19_report.pdf](Report/covid19_report.pdf)

The PDF report explains the full project, from raw data to conclusion.

## Results

| Question | Answer |
|---|---|
| 1. When did the waves peak? | Cases on 24 January 2022 (3.44 million a day). Deaths on 26 January 2021 (about 14,900 a day) |
| 2. Which countries were hit hardest? | The United States had the most cases (103.8 million) and deaths (1.12 million). Peru had the most deaths per million. Yemen had the highest fatality rate (18.1%), with little testing |
| 3. How did India's waves compare? | Delta had 1.30 deaths per 100 recorded cases, and Omicron had 0.51 |
| 4. How long after cases do deaths follow? | About 13 days (10 to 26 days in seven countries, from September 2020 to June 2021) |
| 5. Which US states had the highest death rates? | Arizona was highest (455 per 100,000 people). Hawaii was lowest (130) |

### Top 10 countries

CFR (case fatality rate) means deaths for every 100 recorded cases.

![Top 10 countries by cases, deaths, deaths per million and fatality rate](images/top_10_countries.png)

### India: Delta and Omicron

![India's Delta and Omicron waves](images/india_waves.png)

## Conclusion

- **The biggest wave was not the deadliest.** Omicron brought the most cases, but the most deaths came in 2021. Case numbers alone do not show how serious a wave is.
- **Country size changes the picture.** The United States leads in total numbers, but Peru and several European countries lost more people for their size.
- **Cases give an early warning.** Deaths followed cases by about two weeks, which gives hospitals some time to prepare.
- **Smaller places need attention.** US counties with fewer people had higher death rates.

## Limits

- Only recorded cases and deaths are counted. Many infections were never tested.
- Rates are not adjusted for age.
- Some countries reported many old deaths on one day.
- The results show links, not causes.

## Run it yourself

1. Install the tools: `pip install pandas numpy matplotlib scipy plotly kaleido notebook`
2. Open and run `Clean_Data/covid19_data_cleaning.ipynb`. It downloads the raw data by itself and saves the three clean files.
3. Copy the three clean files into the `Analysis` folder.
4. Open and run `Analysis/covid19_data_analysis.ipynb`.
5. Open and run `Dashboard/covid_analysis.ipynb`. It needs Google Chrome to save the PNG charts.

On Kaggle, add the three clean files as a dataset instead of doing step 3.

## Data source

Data: [COVID-19 Data Repository by CSSE at Johns Hopkins University](https://github.com/CSSEGISandData/COVID-19), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data was cleaned and changed for this project.

## Author

**Nabamit Dutta** | [GitHub](https://github.com/Nabamit)
