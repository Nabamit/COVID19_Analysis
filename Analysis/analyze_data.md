# Data Analysis

This page explains what was analysed, which tests were used and what they showed. All code and charts are in the notebook [covid19_data_analysis.ipynb](covid19_data_analysis.ipynb).

- **Data used:** the three files in [Clean_Data](../Clean_Data/clean_data.md)
- **Tools:** Python, pandas, matplotlib and SciPy
- **Period:** 22 January 2020 to 9 March 2023

## Questions

1. How many cases and deaths were recorded, and when did the waves peak?
2. Which countries had the most cases, the most deaths and the highest fatality rate?
3. How did India's Delta and Omicron waves compare?
4. How long after cases do deaths follow?
5. Which US states had the highest death rates?

## Measures used

| Measure | Formula | Why it is used |
|---|---|---|
| Cases per million | cases / population × 1,000,000 | Compares countries of different sizes |
| Deaths per million | deaths / population × 1,000,000 | Compares countries of different sizes |
| Deaths per 100,000 | deaths / population × 100,000 | Compares US states and counties |
| CFR (case fatality rate) | deaths / recorded cases × 100 | Shows how deadly the recorded cases were |
| 7-day average | average of the last 7 days | Removes the weekend effect |
| Doubling time | 14 × ln(2) / ln(cases on day 14 / cases on day 0) | Shows how fast cases grew at the start |

Countries with fewer than 10,000 cases were left out when comparing rates. This leaves 180 of 196 countries.

## Types of analysis

| Type | What was done | Main result |
|---|---|---|
| **Univariate** (one column) | Mean, median, spread, outliers, histograms, box plots, top 10 charts, world trend | A few countries have very large numbers. The top 10 countries hold 59% of all cases |
| **Bivariate** (two columns) | Pearson and Spearman correlation, scatter plots, early growth curves | Countries with more cases per million also had more deaths per million |
| **Multivariate** (three or more columns) | Heatmap of country, quarter and deaths, and a correlation chart | Peru had the worst quarter: 1,527 deaths per million in January to March 2021 |
| **Time delay** | Deaths compared with cases from 0 to 35 days earlier | Deaths came about 13 days after cases |

## Hypothesis tests

**How to read this table**
- **H0** is the idea that there is no difference or no link. "Rejected" means the data does not support it.
- **Effect size** shows how big the difference or link is. It matters more than the p-value here, because large data gives very small p-values.

The data is strongly skewed, so tests that do not need a normal distribution were used.

| No. | Question | Test | H0 | Adjusted p-value | Effect size | Result |
|---|---|---|---|---|---|---|
| 1 | Do countries with more cases per million have more deaths per million? | Spearman correlation | There is no link | 1.7e-35 | rho = 0.77 | Rejected |
| 2 | Was the fatality rate different in 2020 and 2022? | Wilcoxon signed-rank | Same in both years | 1.3e-23 | Median 1.77% to 0.48% | Rejected |
| 3 | Do death rates differ between US states? | Kruskal-Wallis | Same in every state | 1.9e-164 | epsilon² = 0.29 | Rejected |
| 4 | Do death rates differ by county size? | Kruskal-Wallis | Same for every size | 6.7e-71 | epsilon² = 0.11 | Rejected |
| 5 | Are fewer cases reported at weekends? | Wilcoxon signed-rank | Same as weekdays | 5.3e-26 | Weekend = 75% of weekday | Rejected |

### What each test means

1. **Spearman correlation** checks if two columns go up together. It uses ranks, so very large countries do not control the result. The link is strong (180 countries).
2. **Wilcoxon signed-rank** compares the same countries at two times. The fatality rate fell in 150 of 161 countries.
3. **Kruskal-Wallis** compares many groups at once. The state explains a good part of the difference between counties (48 states, 3,109 counties).
4. **Kruskal-Wallis by county size** shows higher death rates in smaller counties. The median is 462 per 100,000 in counties under 10,000 people, and 309 in counties over 250,000.
5. **Wilcoxon signed-rank by week** compares the weekend with the weekdays of the same week (157 weeks). The drop comes from late reporting, not from fewer infections.

**Holm adjustment:** five tests were done, so the p-values were adjusted to lower the chance of a false result.

**Shapiro-Wilk test:** used before test 1 to check if the data is normal. It is not, so Spearman was chosen.

## Answers

| Question | Answer |
|---|---|
| 1. Totals and waves | 676.6 million cases and 6.88 million deaths. Cases peaked on 24 January 2022, and deaths on 26 January 2021 |
| 2. Countries | The United States had the most cases and deaths. Peru had the most deaths per million (6,658). Yemen had the highest CFR (18.1%), with little testing |
| 3. India | About 267,000 deaths in Delta and 42,000 in Omicron. Delta had 1.30 deaths per 100 recorded cases, and Omicron had 0.51 |
| 4. Delay | About 13 days. The range was 10 to 26 days in seven countries, from September 2020 to June 2021 |
| 5. US states | Arizona was highest (455 per 100,000) and Hawaii was lowest (130) |

## Limits

- Only recorded cases and deaths are counted, and testing was very different between countries.
- Rates are not adjusted for age.
- Some countries reported many old deaths on one day.
- Nearby counties and weeks that follow each other are not fully independent, so the p-values in tests 3, 4 and 5 look stronger than they really are.
- The results show links, not causes.
