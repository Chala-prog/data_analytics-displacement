# CV and LinkedIn snippets (do NOT commit to GitHub)

## CV project entry
**Displacement Trends Across Africa** | Python, pandas, matplotlib, UNHCR open data | github.com/Chala-prog/data_analytics-displacement
- Analysed 18 years (2008-2025) of UNHCR official population statistics for African countries, covering refugees, asylum-seekers and IDPs, using Python and the UNHCR open data API.
- Found that displacement rose from 18.3M to 41.6M between 2015 and 2025 (+127%), with IDPs accounting for 73% of the increase and three countries (Sudan, DR Congo, Nigeria) holding 45% of the total.
- Cleaned a multi-level statistical dataset to avoid double counting, and documented data limitations such as coverage changes and registration effects.
- Produced charts, summary tables and a one-page executive summary for non-technical readers.

## Shorter version (one line)
Analysed UNHCR open data on displacement across Africa (2008-2025) in Python: total up 127% in a decade, 73% of the rise from IDPs; documented methods and limitations on GitHub.

## LinkedIn post (draft)
I built my first humanitarian data project: how displacement has changed across Africa, using UNHCR's open data.

What I found:
- Refugees, asylum-seekers and IDPs in African countries rose from about 18M (2015) to about 42M (2025).
- IDPs account for roughly 73% of that increase.
- Sudan, DR Congo and Nigeria hold 45% of the total.
- The total fell in 2025 for the first time in years. I flagged this as something to investigate rather than explain, because the data show that it happened but not why.

The part I learned most from: the raw file stores every level of breakdown, so a simple sum counts people several times. Checking this before analysing mattered more than any chart.

Code, charts and limitations: github.com/Chala-prog/data_analytics-displacement
#DataAnalytics #Humanitarian #UNHCR #Python

## Interview talking points
- **Question:** how has displacement changed, and where?
- **Hardest part:** avoiding double counting in a multi-level dataset; IDP data starting only in 2008.
- **A decision I made:** year-end values only, because the portal mixes year-end and mid-year points.
- **Limitation I would raise first:** the 2025 IDP fall is not explained by this analysis.
- **What I would do next:** add displaced people per 1,000 inhabitants and a map.
