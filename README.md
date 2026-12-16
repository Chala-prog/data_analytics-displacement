# Displacement Trends Across Africa

**A data analytics portfolio project using public UNHCR data**
Author: **[Your Name]** | [LinkedIn] | [Email]

> **Question:** How have the numbers of refugees, asylum-seekers and internally displaced people (IDPs) changed across African countries over time, and which countries drive those changes?

**Tools:** Python (pandas, matplotlib, requests), Jupyter, Git/GitHub
**Data:** UNHCR Refugee Statistics (public, aggregated, no personal data)
**Main file:** [`project-1-displacement-trends/Displacement_Trends_Africa.ipynb`](project-1-displacement-trends/Displacement_Trends_Africa.ipynb)

---

## 1. The problem

Humanitarian planners, programme managers and advocacy teams need a clear picture of where displacement is growing, where it is shrinking, and which crises dominate the regional total. Without it, attention and funding can follow headlines instead of trends.

This project answers five sub-questions:

1. How has total displacement in Africa changed year by year?
2. Which countries host or contain the most displaced people today?
3. Which countries saw the largest increases and decreases over the last decade?
4. Which African countries are the largest origins of refugees and asylum-seekers?
5. How complete and consistent is the underlying data?

## 2. Dataset and source

| Item | Detail |
|---|---|
| Source | UNHCR Refugee Statistics, population statistics API (`api.unhcr.org/population/v1/population/`) |
| Web access | https://www.unhcr.org/refugee-statistics/ |
| Context | https://www.unhcr.org/africa/ |
| Coverage | 54 African countries (ISO3 list in the notebook), from 2005 to the latest available year |
| Granularity | Year x country of origin x country of asylum (aggregated figures only) |
| Date downloaded | [DD Month YYYY, shown in notebook section 6] |
| Data protection | Public aggregate statistics only. No confidential or identifiable beneficiary data. |

Two queries are used: **A**, people in African countries of asylum (this includes IDPs), and **B**, refugees and asylum-seekers from African countries of origin.

## 3. Tools and methods

- **requests** to download from the API with pagination and local caching
- **pandas** to clean, aggregate and calculate year-on-year change and compound annual growth rate (CAGR)
- **matplotlib** for stacked areas, ranked bars, trend lines and a heatmap
- Auto-generated key-figure sentences, so written findings always match the data

## 4. Process and key decisions

| Decision | Choice | Reason |
|---|---|---|
| Geography | 54 African states by ISO3 code | Clear and reproducible. Western Sahara excluded because UNHCR reports it differently. |
| Population groups | Refugees + asylum-seekers + IDPs | Matches the question. Other groups remain in the data but are not in the headline total. |
| Host view | Group by country of asylum | UNHCR reports IDPs under the country where they are displaced. |
| Origin view | Group by country of origin | Shows which crises generate cross-border movement. |
| Missing values | Set to 0 for summing only, and flagged | A zero may mean "not reported", so coverage is checked separately. |
| Growth rates | Percentage growth only where the base-year total is at least 10,000 | Avoids misleading percentages from tiny starting numbers. |
| Views A and B | Never added together | A refugee appears in both views, so adding them would double count. |

## 5. Findings

> **[TODO before publishing]** Run the notebook on the real data, then replace everything in this section with your own results. Paste the generated sentences from `outputs/key_figures.md` and add context from UNHCR country pages, with citations. Do not publish this section with placeholders.

**Overall trend**
- [Regional total in the latest year vs the base year, and the peak year. Add chart reference.]

**Concentration**
- [Share of the total held by the top 3 countries.]

**Biggest changes**
- [Countries with the largest increase and decrease since the base year, and what drove them according to UNHCR sources.]

**IDPs vs refugees**
- [Which group is larger, and which grew faster.]

**Origins**
- [Largest African origins of refugees and asylum-seekers.]

### Selected charts

Add these after running the notebook (they are created in `project-1-displacement-trends/outputs/`):

![Displaced people in Africa by group](project-1-displacement-trends/outputs/01_africa_total_by_group.png)
![Top 10 countries](project-1-displacement-trends/outputs/02_top10_countries_latest.png)
![Biggest changes](project-1-displacement-trends/outputs/04_biggest_changes.png)

## 6. Limitations

- **Estimates, not exact counts.** Figures come from government and UNHCR registration, can be revised, and vary in quality by country.
- **Definitions differ.** IDP figures depend on national assessment methods and timing.
- **Zero can mean "not reported".** This may understate some country-years.
- **Stock, not flow.** The data show year-end totals, not how many people were newly displaced in the year.
- **Registration is not need.** The data show who is counted, not how severe needs are or how good the response is.
- **Description, not explanation.** The analysis shows patterns. Causes require external context.
- **Independent project.** This is not an official UNHCR product.

## 7. Final output and how it can be used

| Output | Use |
|---|---|
| `outputs/*.png` | Charts for briefings, reports and slides |
| `outputs/africa_totals_by_year.csv` | Regional time series for dashboards |
| `outputs/change_base_to_latest.csv` | Country change table for prioritisation discussions |
| `outputs/origins_by_year.csv` | Origin-country time series |
| `outputs/key_figures.md` | Auto-generated summary sentences |

**Example uses:** a regional briefing note, a funding or advocacy brief showing where displacement is growing, or the data source for a Power BI or Tableau dashboard.

## 8. Repository structure

```
data_analytics-displacement/
├── README.md
├── requirements.txt
├── .gitignore
└── project-1-displacement-trends/
    ├── Displacement_Trends_Africa.ipynb
    ├── data/
    │   ├── raw/          (cached API downloads)
    │   └── processed/    (cleaned CSVs)
    └── outputs/          (charts and summary tables)
```

## 9. How to reproduce

```bash
git clone https://github.com/Chala-prog/data_analytics-displacement.git
cd data_analytics-displacement/project-1-displacement-trends
pip install -r ../requirements.txt
jupyter notebook Displacement_Trends_Africa.ipynb
```

Choose **Run All**. If the API is unavailable, download the same data from the UNHCR Refugee Data Finder and save it as `data/raw/unhcr_A_hosted_in_africa.csv` and `data/raw/unhcr_B_origin_africa.csv` (details in the notebook).

## 10. My contribution

I designed the question, selected and cleaned the data, wrote all code, produced the visualisations and wrote the interpretation and limitations. [Mention any tutorials or templates you adapted.]

## 11. Skills demonstrated

API data collection | Data cleaning and validation | Exploratory analysis | Time-series and growth analysis | Data visualisation | Documentation and communication of findings | Responsible use of public humanitarian data

---
*Data: UNHCR Refugee Statistics. Not affiliated with or endorsed by UNHCR.*
