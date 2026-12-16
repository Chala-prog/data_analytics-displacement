# Data Analytics Portfolio: Humanitarian & Displacement Analysis

Hi, I'm **[Your Name]**, a data analyst interested in humanitarian and development work.
This repository contains projects that use **publicly available UNHCR data** to answer questions a humanitarian organisation might ask.

- **Tools:** Python (pandas, matplotlib/plotly), SQL, Excel, Power BI / Tableau, Git
- **Data policy:** Only public, open data is used. No confidential organisational information, no identifiable beneficiary data, no proprietary code.
- **Contact:** [LinkedIn URL] | [Email]

---

## Projects at a glance

| # | Question | Tools | Output |
|---|----------|-------|--------|
| 1 | How has forced displacement changed across African countries over time? | Python, UNHCR Refugee Statistics API | Notebook + charts + short report |
| 2 | Which countries in Africa host the most refugees relative to their population, and where is the pressure rising? | Python, SQL, World Bank population data | Ranked analysis + interactive dashboard |
| 3 | Which indicators should a programme manager monitor to understand a refugee response? | Excel/Power BI, UNHCR Operational Data Portal | Indicator framework + dashboard mock-up |

> Replace the "Status" and "Findings" placeholders below with your real results as you complete each project. Do not publish findings you have not verified.

---

## Data sources

| Source | What it provides | Link |
|--------|------------------|------|
| UNHCR Africa regional page | Context, operations and country pages | https://www.unhcr.org/africa/ |
| UNHCR Refugee Data Finder / Statistics API | Refugees, asylum-seekers, IDPs, stateless persons by country of origin and asylum, by year | https://www.unhcr.org/refugee-statistics/ |
| UNHCR Operational Data Portal | Situation-level population figures, maps, reports | https://data.unhcr.org/ |
| Humanitarian Data Exchange (HDX) | Open humanitarian datasets (UNHCR and others) | https://data.humdata.org/ |
| World Bank Open Data | Population figures for ratios | https://data.worldbank.org/ |

Always record the **date you downloaded each dataset** and its **licence/terms of use** in the project's `data/README.md`.

---

## Project 1: Displacement trends across Africa

**Status:** [Planned / In progress / Complete]

### 1. Problem
How has the number of refugees, asylum-seekers and internally displaced people changed across African countries over the last 10-20 years, and which countries and crises drive those changes?

### 2. Dataset and source
UNHCR Refugee Statistics (population figures by year, country of origin and country of asylum). Downloaded via the UNHCR API or CSV export on [date].

### 3. Tools and methods
- Python (pandas) to clean and reshape data
- Year-on-year change and percentage change calculations
- Line, bar and heatmap visualisations
- Optional: choropleth map of the latest year

### 4. Process and key decisions
- Which population categories I included and why (e.g. refugees vs IDPs)
- How I handled missing years, rounding and revised figures
- Why I chose absolute numbers vs percentage change for specific charts

### 5. Findings
- [Finding 1, with figure/chart reference]
- [Finding 2]
- [Finding 3]

### 6. Limitations
- Figures are estimates and may be revised by UNHCR
- Definitions differ across population types, so totals can mislead if combined carelessly
- Data reflects registration and reporting capacity, not necessarily actual need

### 7. Output and how it can be used
A reproducible notebook and a 2-page summary. A regional team could use it to brief stakeholders on long-term displacement patterns and prioritise attention.

**Files:** `project-1-displacement-trends/` (notebook, `data/`, `outputs/`, `README.md`)

---

## Project 2: Refugee hosting pressure by country

**Status:** [Planned / In progress / Complete]

### 1. Problem
Which African countries host the most refugees relative to their national population, and where has that ratio increased the most in recent years? Absolute numbers hide the burden on smaller host countries.

### 2. Dataset and source
- UNHCR Refugee Statistics (refugees by country of asylum)
- World Bank population data (for the ratio)

### 3. Tools and methods
- SQL (joining refugee and population tables, window functions for year-on-year change)
- Python or Power BI/Tableau for the dashboard
- Metric: refugees per 1,000 inhabitants

### 4. Process and key decisions
- Country-name matching between datasets (ISO3 codes used for joins)
- Choice of metric and why
- How I treated countries with incomplete data

### 5. Findings
- [Top 5 countries by absolute number vs by ratio, and what differs]
- [Countries with the fastest rise in ratio]

### 6. Limitations
- Population denominators are estimates
- The ratio does not capture local concentration (e.g. camps in specific districts)
- Does not account for economic capacity or services

### 7. Output and how it can be used
An interactive dashboard (link/screenshots below) that a funding or advocacy team could use to see where hosting pressure is greatest.

**Dashboard link:** [URL]
**Screenshots:** `project-2-hosting-pressure/screenshots/`

---

## Project 3: Monitoring indicators for a refugee response

**Status:** [Planned / In progress / Complete]

### 1. Problem
Which indicators should programme managers monitor to understand the performance of a refugee response operation, and how should they be presented so decisions are easy to make?

### 2. Dataset and source
Public situation data from the UNHCR Operational Data Portal for one chosen situation (e.g. [name the situation]), plus any public sector indicators (registration, shelter, education, health) available there.

### 3. Tools and methods
- Review of the public data to identify available indicators
- Indicator framework (indicator, definition, source, frequency, target, owner)
- Excel or Power BI dashboard with trend, status (on/off track) and data-quality checks

### 4. Process and key decisions
- How I selected indicators (relevance, availability, reliability, frequency)
- How I defined "on track" thresholds (state clearly that these are illustrative)
- What I excluded and why

### 5. Findings
- [What the public data can and cannot tell a programme manager]
- [Gaps in reporting frequency or completeness]

### 6. Limitations
- Targets are assumptions, as real programme targets are not public
- Only public data was used, so internal programme data is absent

### 7. Output and how it can be used
An indicator framework and dashboard template that a programme or M&E team could adapt to its own data.

---

## Repository structure

```
data_analytics/
├── README.md                      <- this file
├── .gitignore
├── requirements.txt
├── project-1-displacement-trends/
│   ├── README.md
│   ├── data/                      <- raw/ and processed/ (small public files only)
│   ├── notebooks/
│   └── outputs/
├── project-2-hosting-pressure/
│   ├── README.md
│   ├── sql/
│   ├── data/
│   ├── screenshots/
│   └── outputs/
└── project-3-monitoring-indicators/
    ├── README.md
    ├── data/
    ├── screenshots/
    └── outputs/
```

## How to reproduce

```bash
git clone https://github.com/<your-username>/data_analytics.git
cd data_analytics
pip install -r requirements.txt
jupyter notebook
```

## Responsible data use

- Only public, synthetic or properly authorised data is used.
- No personal or identifiable beneficiary data is included.
- Data sources are credited and their terms of use followed.
- Findings are exploratory analysis for portfolio purposes and are **not official UNHCR statistics**. This portfolio is not affiliated with or endorsed by UNHCR.

## My contribution

All analysis, code, visualisations and write-ups in this repository were done by me. [Mention any tutorials or templates you adapted.]

## Skills demonstrated

Data cleaning and validation | Exploratory analysis | SQL | Python | Dashboarding | Indicator design | Documentation and communication of findings

---
*Last updated: December 2026*
