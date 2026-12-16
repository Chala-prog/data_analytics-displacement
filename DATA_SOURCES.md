# Data Sources and Terms

## Source
UNHCR Refugee Data Portal, data series `PopStatsOfficial` ("official population statistics on people affected by forced displacement and statelessness").
- Portal: https://refugeedata.unhcr.org/
- API guide: https://refugeedata.unhcr.org/en/documentation/technical-reference/api/
- Context: https://www.unhcr.org/africa/

Download date: 16 December 2026.

## What is in this repository
- **Included:** small, aggregated tables derived from the source (`data/processed/`, `outputs/`).
- **Not included:** the full raw download. The notebook downloads it once and keeps it locally in `data/raw/`, which is excluded by `.gitignore`.

## Terms of use
The data are published by UNHCR under its own terms of use and attribution requirements. Before reusing or redistributing the derived tables, read the terms on the portal and credit UNHCR as the source. [Add a link to the exact terms page you checked.]

## Data protection
Only public, aggregated statistics are used. The repository contains no confidential organisational information, no identifiable beneficiary data and no proprietary code.

## Disclaimer
This is an independent portfolio project. It is not an official UNHCR product and is not endorsed by UNHCR. Figures are exploratory analysis and should not be cited as official UNHCR statistics. For official figures, use the UNHCR portal.
