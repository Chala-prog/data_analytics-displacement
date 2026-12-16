# Displacement Trends Across Africa

**A data analytics portfolio project using public UNHCR data**
Author: **Chala Wakshuma** | www.linkedin.com/in/chala-wakshuma-a3b681184 | sanyiihundaol@gmail.com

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
| Source | UNHCR Refugee Data Portal, data series `PopStatsOfficial` (official population statistics on forced displacement and statelessness) |
| Portal | https://refugeedata.unhcr.org/ |
| Access | Open Data API, single bulk CSV download: `https://api-data.unhcr.org/api/v0/data/export/PopStatsOfficial` (no key needed) |
| API guide | https://refugeedata.unhcr.org/en/documentation/technical-reference/api/ |
| Context | https://www.unhcr.org/africa/ |
| Coverage | 54 African countries (ISO3 list in the notebook), year-end values from 2008 to the latest year |
| Population groups | Refugees under UNHCR's mandate (`REF_UNHCR`), asylum-seekers (`ASY`), IDPs (`IDP_IDMC`) |
| Date downloaded | [DD Month YYYY, printed in notebook section 6] |
| Data protection | Public aggregate statistics only. No confidential or identifiable beneficiary data. |

The raw CSV is not committed to the repo (it is large and subject to UNHCR's terms of use). The notebook downloads it once and caches it locally.

## 3. Tools and methods

- **requests** for one bulk download from the UNHCR Data API, cached locally (follows UNHCR's fair-use guidance)
- **pandas** for schema checks, removal of duplicate aggregation levels, aggregation, year-on-year change and compound annual growth rate (CAGR)
- **matplotlib** for stacked areas, ranked bars, trend lines and a heatmap
- Auto-generated key-figure sentences, so written findings always match the data

## 4. Process and key decisions

| Decision | Choice | Reason |
|---|---|---|
| Geography | 54 African states by ISO3 code | Clear and reproducible. Western Sahara excluded because it is reported differently. |
| Population groups | `REF_UNHCR`, `ASY`, `IDP_IDMC` (falls back to `IDP_UNHCR` if needed) | Matches the question. `IDP_IDMC` is the series UNHCR uses for global displacement totals. |
| Time | Year-end (December) values only | The portal mixes year-end and mid-year points. Mixing them creates false jumps. |
| Double counting | Keep total (`_T`) rows for sex, age and origin breakdowns | The raw file stores every level of disaggregation, so summing all rows would count people several times. |
| Host view | Group by country of asylum | IDPs are reported in the country where they are displaced. |
| Origin view | Group by country of origin, refugees and asylum-seekers only | IDPs have not crossed a border. |
| Start year | 2008 | IDP data begins in 2008. Earlier totals would exclude IDPs, creating a false jump of +7.2 million in 2008. |
| Missing values | Treated as 0 for summing, with a coverage check | A missing record may mean "not reported". |
| Growth rates | Percentage growth only where the base-year total is at least 10,000 | Avoids misleading percentages from small numbers. |
| Views A and B | Never added together | A refugee appears in both views. |

## 5. Findings

All figures are year-end values from UNHCR's official population statistics (`PopStatsOfficial`), for 54 African countries. The series starts in 2008 because IDP data begins that year.

**1. Displacement in Africa has more than doubled in a decade, driven mostly by IDPs.**
At the end of 2025 there were about **41.6 million** refugees, asylum-seekers and IDPs in African countries (10.5 million refugees, 2.0 million asylum-seekers, 29.2 million IDPs), compared with **18.3 million** at the end of 2015 (+127%). Of the 23.3 million increase, about **17.0 million (73%)** is IDPs, 5.7 million refugees and 0.6 million asylum-seekers (see `africa_totals_by_year.csv`).

**2. The total peaked in 2024 and fell in 2025, but refugee numbers kept rising.**
The highest year-end total was **44.0 million in 2024**. In 2025 it fell by 2.4 million (-5.4%), the only fall of this size since 2008. The fall comes entirely from IDPs (33.2 million to 29.2 million), while refugees rose from 9.2 million to 10.5 million and asylum-seekers from 1.6 million to 2.0 million. The reasons for the IDP fall are not tested here (see Limitations).

**3. The fastest growth came in 2023.**
The total rose by 5.6 million (+15.5%) in 2023, the largest yearly increase in the series. Other years of strong growth were 2014 to 2015 and 2017 to 2021, each between about +10% and +17%.

**4. A few countries account for much of the total.**
Sudan, the Democratic Republic of the Congo and Nigeria together hold **45%** of the regional total. Sudan alone has about 10.0 million displaced people (roughly one quarter).

**5. Sudan accounts for the largest increase since 2015.**
Largest increases, 2015 to 2025: Sudan (+6.4 million), DR Congo (+2.9 million), Ethiopia (+2.3 million), Somalia (+2.2 million), Burkina Faso (+2.1 million, from a very small base of about 34,000), Nigeria (+1.7 million), Chad (+1.7 million) and Uganda (+1.4 million).

**6. Sudan is also the largest African origin of refugees and asylum-seekers.**
About **3.76 million** people from Sudan were registered as refugees or asylum-seekers at the end of 2025.

**7. Not every change reflects a real trend.**
South Africa shows the largest decrease (-1.08 million). This follows the 2015 base year, when asylum-seeker numbers were unusually high across the region (1.37 million, falling to 0.54 million in 2016). Changes like this can reflect case backlogs and registration practice rather than people leaving.

*Context for these patterns should be added from UNHCR country pages, with citations: [add 2 or 3 source links, for example the UNHCR Sudan and DR Congo situation pages].*

### Selected charts

Add these after running the notebook (they are created in `project-1-displacement-trends/outputs/`):

![Displaced people in Africa by group](project-1-displacement-trends/outputs/01_africa_total_by_group.png)
![Top 10 countries](project-1-displacement-trends/outputs/02_top10_countries_latest.png)
![Biggest changes](project-1-displacement-trends/outputs/04_biggest_changes.png)

## 6. Limitations

- **Estimates, not exact counts.** Figures come from government and UNHCR registration, can be revised, and vary in quality by country.
- **Definitions differ.** IDP figures depend on national assessment methods and timing.
- **Zero can mean "not reported".** This may understate some country-years.
- **Coverage changes over time.** If more countries start reporting a group, totals can rise without displacement changing (see the coverage chart).
- **Year-end only.** Mid-year points are excluded from trends.
- **IDP series starts in 2008.** Comparisons across 2008 would be misleading, so the analysis starts there.
- **The 2025 fall in IDPs is not explained.** The data show that it happened, not why. IDP figures come from a different compilation and can be revised or reflect returns, reassessment or changes in methods.
- **Base-year sensitivity.** The 2015 comparison year had a regional peak in asylum-seekers, which affects some country changes (for example South Africa).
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

Bulk data download via API | Data cleaning and validation | Exploratory analysis | Time-series and growth analysis | Data visualisation | Documentation and communication of findings | Responsible use of public humanitarian data

---
*Data: UNHCR Refugee Statistics. Not affiliated with or endorsed by UNHCR.*
