# Global Development Dashboard — World Bank WDI (Power BI)

A Power BI project built on **live data from the World Bank API**: 14 World Development Indicators for 217 economies, 2000–2025 (~88K data points), modeled as a star schema with 37 DAX measures, validated against the World Bank's own published world aggregates.

**Author:** Bright Boateng · [LinkedIn](https://www.linkedin.com/in/bright-boateng-999794383) · [GitHub](https://github.com/brightboatengjay-tech)

![Global Overview](images/01-global-overview.png)

---

## Business questions

1. How has the world changed since 2000 — wealth, health, and access to electricity and the internet?
2. How unequal are outcomes across regions and income groups?
3. Where are the biggest remaining gaps, and where has progress been fastest?

## Key insights (2024, the latest year with near-complete coverage)

| | High-income economies | Low-income economies | Gap |
|---|---|---|---|
| Share of world population | 17.2% | 9.2% | |
| Share of world GDP | 64.4% | 0.5% | |
| GDP per capita | $51,187 | $828 | ~62× |
| Life expectancy | 80.4 yrs | 65.2 yrs | 15 yrs |
| Infant mortality (per 1,000 births) | 4.2 | 44.8 | ~11× |
| Internet users | 93.1% | 19.5% | |
| Access to electricity | ~100% | 48.8% | |

- **Connectivity exploded.** Internet use went from 6.7% of people in 2000 to 71.4% in 2024; electricity access rose from 78.2% to 91.9%.
- **Electricity is now an African story.** People without electricity fell from 1.33 billion (2000) to 655 million (2024) — and 579 million of them (88%) live in Sub-Saharan Africa.
- **Fastest health gains came from the furthest behind.** Sub-Saharan Africa added 11.2 years of life expectancy since 2000; Malawi (+21.4), Rwanda (+20.2) and Zambia (+20.0) lead every country.
- **COVID shows clearly in the data.** World GDP growth fell to −2.8% in 2020 and rebounded to +6.5% in 2021; life expectancy dropped from 72.8 (2019) to 71.2 (2021) before recovering to 73.5 (2024). Median inflation peaked at 7.9% in 2022.

## Pages

| Global Overview | Economy | Health & Infrastructure |
|---|---|---|
| ![](images/01-global-overview.png) | ![](images/02-economy.png) | ![](images/03-health-infrastructure.png) |

- **Global Overview** — population, GDP, GDP per capita, life expectancy, internet and electricity trends; population vs GDP share by income group. Slicers: Year, Region.
- **Economy** — GDP-weighted growth, median inflation, labor-force-weighted unemployment, economies table with GDP-per-capita rank, regional GDP share. Slicers: Year, Income Group.
- **Health & Infrastructure** — life expectancy by region, infant mortality by income group, people without electricity / offline over time, biggest life-expectancy gains since 2000. Slicers: Year, Region.

## Data model

```
Countries (1) ──< Indicator Values (*) >── (1) Indicators
                         │ (*)
                         │
                       (1)
                       Years
```

| Table | Rows | Role |
|---|---|---|
| Indicator Values | ~88K | Fact (long format) — one row per economy × indicator × year |
| Countries | 296 | Dimension — 217 economies + 79 World Bank aggregates (flagged and excluded from every measure), with region, income group, lending type, capital, lat/long |
| Indicators | 14 | Dimension — code, friendly name, category, unit |
| Years | 26 | Calculated year dimension, 2000–2025 |

**Power Query:** the fact table calls `api.worldbank.org/v2` once per indicator with `Web.Contents` using `RelativePath` + `Query` options (so the dataset stays refreshable in the Power BI Service), parses the JSON, and follows the API's paging. Countries come from the API's country endpoint. The data refreshes with one click.

## DAX highlights

- **"Latest available value" engine.** Countries report with different lags, so every measure takes, for each economy, the most recent non-blank value at or before the selected year (`LASTNONBLANKVALUE`), then aggregates. Selecting 2024 never silently drops countries that haven't published yet.
- **Correct aggregation of rates.** Averaging country percentages is wrong. Each rate is weighted by the right denominator:
  - GDP per capita = Σ GDP ÷ Σ population
  - Life expectancy, electricity, internet, urbanization → population-weighted
  - **Infant mortality → weighted by estimated births** (population × crude birth rate)
  - **Unemployment → weighted by labor force**
  - GDP growth, health spending % GDP → GDP-weighted
- **Median inflation** (`MEDIANX`) instead of a mean, so a few hyperinflation economies don't distort the global figure.
- Shares of world total, GDP-per-capita rank (`RANKX` over `ALLSELECTED`), change since 2000, people without electricity / offline.

## Validation

Every headline measure was reconciled to the World Bank's own published **World** aggregate (`WLD`), which is not used by the measures themselves:

| Measure | 2000 (model / WB) | 2010 | 2024 |
|---|---|---|---|
| GDP per capita (US$) | 5,503 / 5,513 | 9,555 / 9,555 | 13,698 / 13,717 |
| Life expectancy (yrs) | 67.6 / 67.7 | 70.7 / 70.7 | 73.5 / 73.5 |
| Infant mortality (per 1,000) | 53.2 / 53.3 | 37.0 / 36.7 | 27.6 / 27.7 |
| Unemployment (%) | 6.12 / 6.11 | 6.29 / 6.28 | 4.87 / 4.81 |

2024 also matched on electricity access (91.93% / 91.93%), internet users (71.4% / 71.2%), GDP growth (2.87% / 2.90%) and urban share (57.5% / 57.6%).

**What validation caught:** the first version weighted infant mortality and unemployment by population and came out at **19.0 vs 27.7** and **5.13% vs 4.81%**. Infant mortality is a rate per *birth*, and high-fertility countries have both more births and higher rates; unemployment is a rate per *worker*. Adding crude birth rate and labor force as weights brought both in line.

## Data notes

- Source: [World Bank World Development Indicators](https://datacatalog.worldbank.org/search/dataset/0037712) via the [World Bank API](https://api.worldbank.org/v2), licensed CC BY 4.0. Data retrieved November 2026.
- 2025 is incomplete (e.g. life expectancy and electricity end at 2024; 2024 health spending covers 22 economies). The "latest available value" logic carries each country's last reported value forward.
- Small gaps vs WB aggregates are expected: the World Bank imputes missing countries in its regional and world totals; this model uses reported values only.
- GDP figures are in current US$ (nominal).

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Clone or download this repo and open `World Development.pbip`.
3. Click **Refresh**. If prompted, choose **Anonymous** access for `api.worldbank.org` and privacy level **Public**. No files or keys needed.

## Repo structure

```
World Development.pbip                ← open this
World Development.SemanticModel/      ← model as TMDL (tables, Power Query, measures, relationships)
World Development.Report/             ← report pages and visuals (PBIR)
images/                               ← dashboard screenshots
```

## Tools

Power BI Desktop · Power Query (M, Web API, JSON) · DAX · TMDL / PBIP · Git
