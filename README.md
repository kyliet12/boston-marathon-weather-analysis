# Boston Marathon Weather & Elite Pacing Analysis (2015–2019)

## Abstract

Adverse weather conditions significantly challenge distance running performance. In this study, we analyzed elite finishing times and 5k checkpoint splits across five Boston Marathons (2015-2019), paired with race-day meteorological observations. We evaluated field-wide performance shifts amonth the top 50 men and women per year using non-parametric Mann-Whitney U comparisons and within-athlete comparison for repeat elite conpetitors using Wilcoxon signed-rank tests. Across both sexes, severe cold, rain, and sustained headwinds during the 2018 race produced statistically significant slowdowns compared to milder races, driven by both overall more conservative paces and late-race pace degradations over the final hills. Within-athlete analyses showed a majority of repeat competitors finishing slower in 2018 than their comparative baselines. Ultimately, these findings quantify how combined thermal and wind stress alters elite marathon pacing and offer a reproducible framework for weather-adjusting historical race results. 

## Repository Structure
```text
├── main_analysis.ipynb          # Primary research report, statistical tests, and visualizations
├── main_analysis.pdf            # Static PDF export of the primary notebook
├── data_preprocessing.ipynb     # Data cleaning, country-code standardization, and weather merging
├── data_preprocessing.pdf       # Static PDF export of the preprocessing notebook
├── data/
│   ├── raw/                     # Raw Boston Marathon results & weather exports
│   └── processed/
│       ├── elite_per_year.csv          # Top 50 men & women per year (2015–2019)
│       ├── elite_returners.csv         # Multi-year repeat elite athletes & 5k split times
│       └── race_weather_summary.csv    # Course weather metrics (temp, headwind, precipitation)
└── README.md
```

## Data Documentation and Sources

**Boston Marathon Results (2015-2019)**

Adrian Hanft authors the Boston Marathon Data Project, a public GitHub repository summarizing race results from 1897-2019. This is our main data source, downloading the csv's from 2015-2019.

- Link: https://github.com/adrian3/Boston-Marathon-Data-Project/tree/master  

- Terms of Use: There is not a license specified for the repository, but the Boston Marathon race results tables are published on public domain. 

- Ethical Considerations: This dataset contains personal identifying information including runners names, ages, and hometowns. Because this analysis will focus mainly on elite, profession-tier athletes whose performances are already publicly broadcast across news sites, their names will be retained for sports context. In the case that the analysis is expanded to more athletes, their identifying information will be stripped and analyzed through aggregated cohorts (nationality, gender, age bracket) to maintain privacy. 

**BAA Results**

For 2018 and 2019, Hanft fails to provide athlete splits. For these two years, we scraped the splits directly from the BAA website to fill in the missing information. This provides us with 5k splits throughout the race for most athletes. 

- Link: https://www.baa.org/races/boston-marathon/results/  

- Terms of Use: The BAA Privacy Policy explicitly states that race results, times, and splits are shared publicly through BAA websites and apps, and they may be shared with researchers for academic research purposes. No separate terms of use govern access to publicly displayed race results. 

- Ethical Considerations: The same as the Boston Marathon Project listed above. We only utilize this source to fill in missing time splits, so no new ethical considerations are introduced.  

**Historical Weather**

Open-Meteo hosts a historical weather API containing weather information from 1940 to present. We use the API to get weather information for each marathon including the temperature, wind speed, wind direction, and precipitation. 

- Link: https://open-meteo.com/en/docs/historical-weather-api  

- License: Non-Commercial use, limiting to less than 10,000 daily API calls under the CC-BY 4.0 license.  

- Ethical Considerations: NA 

## Reproducability & Usage

**Dependencies:** 
Python 3.10+ with pandas, numpy, matplotlib, seaborn, scipy, and statsmodels

**Data Acquisition:**
The raw results from Hanft's repository can be found in `data/raw/`. If the data is not present, download the 2015 through 2019 results from the [Boston Marathon Data Project](https://github.com/adrian3/Boston-Marathon-Data-Project/tree/master).

**Data Preprocessing:**
Run `data_preprocessing.ipynb` top-to-bottom to obtain and clean raw records and regenerate the files in `data/processed/`

**Analysis:**
Run `main_analysis.ipynb` top-to-bottom to reproduce all summary figures and findings.

## Code License
The analysis code in this repository is released under the MIT License.
