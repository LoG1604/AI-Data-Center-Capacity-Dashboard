<p align="center"><img src="banner.svg" alt="AI Data Center Capacity Dashboard" width="100%"></p>

# AI Data Center Capacity Dashboard

![Excel](https://img.shields.io/badge/Excel-Dashboard-217346) ![Data](https://img.shields.io/badge/Data-Epoch%20AI-14324A) ![Sites](https://img.shields.io/badge/Sites-101-F2A541)

An Excel dashboard showing who holds AI data center capacity, where it is, what it costs and how it's growing.

![Dashboard preview](dashboard.png)

## At a glance

| Sites | Live sites | Current IT power | Capital cost |
|:---:|:---:|:---:|:---:|
| **101** | **81** | **16.5 GW** | **$624.6B** |

## Key findings

- US sites hold about **82%** of current IT power.
- Google, Meta and Amazon together hold about **48%**.
- About 1.9 GW has no known owner, so owner rankings are incomplete.

## What's inside

- KPI cards and 4 charts with country and owner dropdowns
- Growth by year, split into actual and projected
- A combined table with one row per site
- Formulas: `SUMIFS`, `COUNTIFS`, `INDEX-MATCH`, `MAXIFS`

| Sheet | Contents |
|---|---|
| `Dashboard` | KPIs, charts, top 10 sites |
| `Calculations` | Tables behind the charts |
| `Sites` | One row per site |
| `Timelines`, `Chip_Quantities`, `Chip_Types` | Cleaned detail data |
| `Cooling_Equipment` | Chiller and cooling tower catalog |
| `Raw_*` | Original data |

## How to use

1. Download `AI_Data_Center_Dashboard.xlsx`.
2. Open it in Microsoft Excel.
3. Go to the `Dashboard` sheet and pick a country or owner in the yellow cells.

## Notes

- Data is as of 29 December 2026. Values dated later are projections.
- Data was cleaned with Python. The analysis and charts are in Excel.
- Owners and many figures are estimates by the source.

## Data source

Epoch AI, [AI data centers](https://epoch.ai/data/ai-data-centers), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data was cleaned and reshaped for this project.
