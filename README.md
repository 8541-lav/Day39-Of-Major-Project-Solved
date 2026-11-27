# COVID-19 Global Impact Analysis

> **What explained the differences in COVID-19 deaths between countries in the first nine months of the pandemic?**
> An end-to-end data analytics project on the Our World in Data (OWID) COVID-19 dataset: cleaning messy time-series data, deriving epidemiological metrics, and communicating findings visually.

![Global trend](figures/fig01_global_trend.png)

---

## Table of contents
1. [Project overview](#project-overview)
2. [Key insights](#key-insights)
3. [Dataset](#dataset)
4. [Repository structure](#repository-structure)
5. [How to run](#how-to-run)
6. [Data cleaning and assumptions](#data-cleaning-and-assumptions)
7. [Derived metrics](#derived-metrics)
8. [Limitations](#limitations)
9. [Tools used](#tools-used)
10. [Data source and licence](#data-source-and-licence)

---

## Project overview

| | |
|---|---|
| **Goal** | Practise the full analytics pipeline: clean real-world time-series data, handle missing values, derive new metrics, and present findings to a non-technical audience |
| **Focused question** | Between Jan and Sep 2020, which country characteristics (government stringency, age structure, wealth) were most associated with deaths per million people? |
| **Coverage** | 210 countries and territories, 31 Dec 2019 to 19 Sep 2020 |
| **Analysis sample** | 146 countries with population of at least 1 million and at least 1,000 confirmed cases (avoids unstable rates from micro-states) |
| **Deliverables** | Cleaned dataset, documented assumptions, 5 plain-language insights, Jupyter notebook with charts, Word report |

> **Note on the vaccination angle.** The project brief suggests exploring vaccination rollout vs death rates. The OWID file used here is a snapshot that ends on **19 Sep 2020**, before vaccines were available, and it contains **no vaccination columns**. The analysis therefore focuses on the first waves of the pandemic. To extend it to vaccination, download the latest OWID file and the notebook can be re-run with a small addition (see [Next steps](#next-steps)).

---

## Key insights

**1. A global picture that diverged: deaths peaked in April, cases kept climbing.**
By 19 Sep 2020 the world had recorded **30.5 million confirmed cases and 952,724 deaths** (crude fatality rate 3.1%). Daily deaths peaked around 19 April 2020 (about 7,500 per day), while daily cases were still rising on the last day of data (about 289,000 per day). Wider testing, younger patients and improved treatment are plausible reasons, but this data cannot prove which mattered most.

**2. Normalising by population changes the ranking completely.**
Per million people, the hardest-hit countries in the sample were **Peru (949), Belgium (857), Spain (652), Bolivia (647) and Brazil (639)**. India reported the second-highest case total in the world (5.3 million) yet had only 62 deaths per million; Italy had under 0.3 million cases but 590 deaths per million.

![Top countries](figures/fig02_top_countries.png)

**3. Each continent had its own wave, at a different time.**
Europe and North America hit their death peaks in April (10 Apr and 22 Apr), while South America's peak came in September. Africa and Oceania stayed comparatively low. On the final day of data, Europe's 7-day average of new cases (63 per million) was the highest it had been in the whole pandemic, an early sign of a second wave.

![Continent waves](figures/fig03_continent_waves.png)

**4. Older, wealthier countries recorded more deaths per million.**
Deaths per million correlated positively with the Human Development Index (Spearman rho = 0.52), GDP per capita (0.51) and median age (0.47). Countries with a median age of 38 or more had a median of about **97 deaths per million**, against about **12** for countries under 25. Older populations are at higher risk, but richer countries also tested and reported more completely, so part of this gap reflects measurement.

![Drivers](figures/fig06_drivers_scatter.png)

**5. Government stringency alone did not explain outcomes.**
The mean stringency index showed essentially **no correlation** with deaths per million (rho = 0.03, p = 0.70). This does **not** show that restrictions were ineffective: strict measures were often introduced *in response to* severe outbreaks, and 132 of 146 countries imposed strict measures within 20 days of their 100th case, leaving almost no comparison group. Case fatality rates also varied widely (median 2.2%; Italy 12.1% vs New Zealand 1.7%), largely because of differences in how many mild cases were being detected.

![Correlation heatmap](figures/fig07_correlation_heatmap.png)

More charts (country comparison, case fatality rate, doubling time) are in [`figures/`](figures) and in the notebook.

---

## Dataset

* **Source:** [Our World in Data, COVID-19 dataset](https://github.com/owid/covid-19-data) (compiled from Johns Hopkins University CSSE, WHO and other sources)
* **Raw file:** `data/raw/owid-covid-data.csv` (44,785 rows x 41 columns)
* **Granularity:** one row per country per day
* **Key fields used:** `new_cases`, `new_deaths`, `total_cases`, `total_deaths`, `population`, `stringency_index`, `median_age`, `aged_65_older`, `gdp_per_capita`, `human_development_index`, `hospital_beds_per_thousand`, `cardiovasc_death_rate`, `diabetes_prevalence`, `population_density`
* **Not used as primary measures:** testing columns (60 to 65% missing)

---

## Repository structure

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── raw/owid-covid-data.csv          # original, untouched
│   └── processed/
│       ├── covid_clean.csv              # cleaned country-day data + derived metrics
│       ├── country_summary.csv          # one row per country
│       └── key_facts.json               # numbers quoted in the report
├── notebooks/
│   └── covid19_analysis.ipynb           # full pipeline with charts (executed)
├── figures/                             # 8 exported charts (PNG)
└── report/
    └── COVID19_Global_Impact_Report.docx
```

---

## How to run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. (Optional) create a virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open the notebook and run all cells
jupyter notebook notebooks/covid19_analysis.ipynb
```

Running the notebook regenerates `data/processed/*` and every chart in `figures/`.

---

## Data cleaning and assumptions

| # | Issue found | Decision | Rationale |
|---|---|---|---|
| 1 | "World" and "International" rows mixed with countries (528 rows) | Removed from country analysis; World kept separately for the global chart | Prevents double counting |
| 2 | Negative daily values (17 cases, 7 deaths) | Floored at 0 | These are source-side corrections of earlier over-counts, not real negative cases |
| 3 | Missing daily counts (603 rows) | Filled with 0 | They occur before a country's first report, so there was nothing to count |
| 4 | Missing cumulative totals | Carried forward within country; leading gaps set to 0 | Cumulative totals cannot fall |
| 5 | Stringency index reported with a lag | Forward-filled up to 14 days within country | Policies persist until changed |
| 6 | Countries have different start dates | Series not padded | Avoids inventing data |
| 7 | Tiny populations give unstable rates | Analysis sample limited to population >= 1M and >= 1,000 cases (146 of 210 countries) | Reduces noise from micro-states |
| 8 | Skewed data with outliers | Spearman rank correlation used instead of Pearson | Robust to outliers |

---

## Derived metrics

| Metric | Definition |
|---|---|
| 7-day rolling average | Mean of the last 7 daily values (smooths weekday reporting patterns) |
| Per-million rates | Metric / population x 1,000,000 |
| Case fatality rate (CFR) | Total deaths / total confirmed cases x 100, shown once a country has at least 100 cases |
| Doubling time (days) | 7 x ln(2) / ln(cases_t / cases_t-7), computed once cases >= 100 and growing, capped at 365 days |
| Continent curves | Summed daily counts divided by total continent population (population-weighted) |

---

## Limitations

* **Confirmed cases are not true infections.** Testing capacity varied enormously, so case counts and CFR are not comparable at face value.
* **Deaths are also under- or over-reported** in different countries.
* **Correlation is not causation.** Country-level patterns (ecological data) cannot show what caused outcomes for individuals.
* **Snapshot ends 19 Sep 2020**, so later waves, variants and vaccination are not covered.
* **Stringency timing comparison is weak** because nearly all countries went strict quickly.

## Next steps

* Download the current OWID dataset and add vaccination variables (`people_fully_vaccinated_per_hundred`) to test whether faster rollouts coincided with lower death rates.
* Build an interactive Power BI or Tableau dashboard from `data/processed/covid_clean.csv`.
* Add a 1-page executive summary PDF.

---

## Tools used

Python (pandas, NumPy, SciPy, Matplotlib, Seaborn), Jupyter Notebook, Microsoft Word.

## Data source and licence

COVID-19 data by [Our World in Data](https://ourworldindata.org/coronavirus), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Our World in Data and Johns Hopkins University CSSE when reusing.

---

**Author:** *Your Name*  |  **Project:** Day 3 of 5, Data Analytics Portfolio
