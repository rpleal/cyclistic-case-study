# Cyclistic Bike-Share Analysis 

**Google Data Analytics Professional Certificate — Case Study 1**

An end-to-end analysis of how **annual members** and **casual riders** use
Cyclistic's bike-share service in Chicago, with data-driven recommendations to
convert casual riders into paying members.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](#)
[![R](https://img.shields.io/badge/R-tidyverse-276DC3?logo=r&logoColor=white)](#)
[![Quarto](https://img.shields.io/badge/Quarto-Report-3E8E5A?logo=quarto&logoColor=white)](#)
[![pandas](https://img.shields.io/badge/pandas-ETL-150458?logo=pandas&logoColor=white)](#)
[![ggplot2](https://img.shields.io/badge/ggplot2-Viz-696969?logo=rstudio&logoColor=white)](#)

> **View the full report:** [Live HTML demo](https://github.com/rpleal/cyclistic-case-study)

---

## The Business Task

Cyclistic is a bike-share company in Chicago with 5,800+ bikes and 692 stations.
Annual members are far more profitable than casual riders, so the Director of
Marketing wants to **convert casual riders into annual members**.

**Question to answer:** *How do annual members and casual riders use Cyclistic
bikes differently?*

## Tech Stack & Why

| Stage | Tool | Rationale |
|---|---|---|
| ETL / Cleaning | **Python** (pandas) | Best-in-class for merging 12 files, handling millions of rows, and feature engineering |
| Analysis & Viz | **R** (tidyverse, ggplot2) | `dplyr` for expressive aggregation, `ggplot2` for publication-quality charts |
| Reporting | **Quarto** | Reproducible, bilingual (R+Python) report rendered to HTML/PDF |
| Environment | **venv** + **renv** | Isolated, reproducible dependencies for both languages |

## The Data

- **Source:** 12 months of public trip data (Nov 2025 – Oct 2026), provided by
  Motivate International Inc. (Divvy, Chicago).
- **Volume:** ~6M raw rows → ~4.1M rows after cleaning.
- **Privacy:** No personally identifiable information (PII). Trip data cannot be
  linked to individual riders or payment methods.
- **Credibility (ROCCC):** public, real operational data from a live system.

## Methodology (Ask → Prepare → Process → Analyze → Share → Act)

1. **Ask** — Define the business question and stakeholders.
2. **Prepare** — Download and inspect 12 monthly CSVs.
3. **Process** — `data_cleaning.py`: merge, drop missing values, engineer
   `ride_length` / `day_of_week` / `day_name` / `month`, and remove anomalies
   (trips < 1 min or > 150 min, chosen via percentile analysis, not a guess).
4. **Analyze** — Aggregate by user type, weekday, and month in R.
5. **Share** — 5 visualizations + a written report in Quarto.
6. **Act** — Three prioritized marketing recommendations.

## Key Findings

- **Opposite rhythms:** members peak on **weekdays** (short ~11–13 min commutes);
  casuals peak on **weekends** (long ~20+ min leisure rides).
- **Casuals are seasonal:** their ridership drops **~92%** from summer to winter,
  vs. ~78% for members — a weather-dependent, high-risk/high-reward segment.
- **Geographic split:** casuals dominate **tourist stations** (Navy Pier,
  lakefront); members dominate the **business district** (The Loop).

## Recommendations

1. **Weekend Leisure Pass** — a discounted Friday–Sunday tier as a low-risk
   bridge to full annual membership.
2. **Geo-targeted marketing at tourist stations** — QR offers and push alerts at
   Navy Pier / lakefront, at the moment of peak satisfaction.
3. **"Summer Saver" campaign** — convert casuals during the July–August peak,
   locking in revenue through the low-demand winter.

## Project Structure

```
cyclistic-case-study/
├── Dados/
│   ├── Brutos/           # raw CSVs (git-ignored)
│   └── Processados/      # clean.csv (git-ignored, regenerated)
├── imagens/              # exported charts
├── data_cleaning.py      # Python ETL script
├── cyclist_analysis.qmd  # Quarto report (R analysis + viz)
├── requirements.txt      # Python dependencies
└── README.md
```

## How to Reproduce

```bash
# 1. Clone
git clone https://github.com/rpleal/cyclistic-case-study.git
cd cyclistic-case-study

# 2. Python environment + dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Clean the data (place raw CSVs in Dados/Brutos/ first)
python data_cleaning.py

# 4. R environment (restore packages)
R -e "renv::restore()"

# 5. Render the report
quarto render cyclist_analysis.qmd --to html
```

## Data License & Attribution

Trip data made available by **Motivate International Inc.** under the Divvy
system data terms. This is a fictional-company case study built on real Chicago
Divvy data, as part of the Google Data Analytics Professional Certificate.

## Author

**Rodrigo Pedro Leal** — Data Analyst in transition (PhD in Ecology → Data).
R · Python · GIS. [LinkedIn](https://br.linkedin.com/in/rodrigo-pedro-leal-a147681b6)

---

*Built with Python, R, and Quarto.*
