# Dashboard

This folder tells the full story in one notebook and one interactive page.

| File | What it is |
|---|---|
| [covid_analysis.ipynb](covid_analysis.ipynb) | Notebook with explanations, data checks, charts and tests |
| [dashboard.html](dashboard.html) | Interactive dashboard with ten charts on one page |
| [outputs](outputs) | Every chart as a picture (PNG) and as an interactive page (HTML) |

## How to open the dashboard

**[Open the live dashboard](https://nabamit.github.io/COVID19_Analysis/Dashboard/dashboard.html)**

You can also download [dashboard.html](dashboard.html) and open it in your browser. You need an internet connection, because the chart library and maps load from the web.

Move the mouse over a chart to see the exact numbers.

## Charts

The HTML links open the live interactive charts.

| No. | Chart | PNG | HTML |
|---|---|---|---|
| 1 | World cases and deaths by day | [PNG](outputs/01_world_waves.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/01_world_waves.html) |
| 2 | Each year compared | [PNG](outputs/02_year_by_year.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/02_year_by_year.html) |
| 3 | Cases and deaths by month | [PNG](outputs/03_month_heatmap.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/03_month_heatmap.html) |
| 4 | Top 10 countries | [PNG](outputs/04_top_10_countries.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/04_top_10_countries.html) |
| 5 | Growth after the first 100 cases | [PNG](outputs/05_days_since_100_cases.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/05_days_since_100_cases.html) |
| 6 | World map of cases per million | [PNG](outputs/06_world_map.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/06_world_map.html) |
| 7 | World map over time (moving) | Not available | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/07_world_map_over_time.html) |
| 8 | India: Delta and Omicron | [PNG](outputs/08_india_waves.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/08_india_waves.html) |
| 9 | Delay between cases and deaths | [PNG](outputs/09_delay_cases_deaths.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/09_delay_cases_deaths.html) |
| 10 | Death rates in US states | [PNG](outputs/10_us_states.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/10_us_states.html) |
| 11 | Death rates in US counties | [PNG](outputs/11_us_county_map.png) | [HTML](https://nabamit.github.io/COVID19_Analysis/Dashboard/outputs/11_us_county_map.html) |

## Data checks

The notebook uses `assert` lines. If a rule is broken, the notebook stops.

1. The files are complete, with no repeated rows.
2. The totals match the raw data: 676,570,149 cases and 6,881,802 deaths.
3. There are no negative daily numbers, and corrections are rare (0.07% of rows).
4. Setting corrections to 0 never lowers the total.
5. Days with more deaths than cases are marked.

## Tests

| Question | Test | Result |
|---|---|---|
| Was the fatality rate the same in 2020 and 2022? | Two-proportion z-test | No. It fell from 2.27% to 0.33% |
| Are death rates the same in all US states? | Kruskal-Wallis | No (p = 3.7e-165, epsilon² = 0.29) |
| Were the rises and falls around the peaks real trends? | Mann-Kendall | Yes, in all eight periods |
| Do deaths follow cases? | Correlation with a delay | Yes, after about 13 days |
