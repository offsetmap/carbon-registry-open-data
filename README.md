# OffsetMap open data: voluntary carbon offsets by registry

Aggregate tables on the voluntary carbon offset market, reshaped from the Berkeley Carbon Trading Project's Voluntary Registry Offsets Database (VROD). Every number here is derived from VROD. No registry exports of our own are included.

**Source:** Berkeley Carbon Trading Project, Voluntary Registry Offsets Database (CC BY 4.0), https://gspp.berkeley.edu/berkeley-carbon-trading-project/offsets-database

**VROD version:** v2026-10 (the workbook's READ FIRST sheet says it "contains all projects, issuances, and retirements through October 31, 2026").

**Our reshape:** also CC BY 4.0. See LICENSE.

Read the analysis: https://offsetmap.com/blog/ (The Ledger) and https://offsetmap.com/

## Files

### data/issuances_by_registry_year.csv
Credits issued, by registry and vintage year.

| column | meaning |
|---|---|
| registry | VROD "Voluntary Registry" code (for example VCS, GOLD, CAR, ACR, ISO, ART) |
| year | vintage year (VROD's "Credits issued by vintage year" block, 1996 to 2026) |
| credits_issued | sum over all projects in that registry for that vintage year |

### data/retirements_by_registry_year.csv
Credits retired or cancelled, by registry and calendar year.

| column | meaning |
|---|---|
| registry | as above |
| year | year of retirement or cancellation (VROD's "Credits retired or cancelled in" block, 1996 to 2026) |
| credits_retired | sum over all projects in that registry for that year |

Rows with a zero total are omitted.

### data/projects_by_registry_type.csv
Number of offset projects by registry and project type.

| column | meaning |
|---|---|
| registry | as above |
| project_type | VROD "Type" column (for example "SF6 Replacement", "Manure Methane Digester") |
| projects | count of projects in VROD v2026-10 with that registry and type (12,015 projects in total) |

## Method

Each table is a sum of VROD's per-project annual columns on the PROJECTS sheet. A check against the sheet's own "Totals for visible projects" row reconciles exactly for every year from 1996 to 2026, for both issuances and retirements. All 12,015 projects in the workbook are visible in that sheet, so the totals cover the full database.

## Citation

See CITATION.cff. For the source dataset, use the VROD citation: Quartson, P., Haya, B. K., Bernard, T., Abayo, A., Rong, X., So, I. S., and Elias, M. (2026). Voluntary Registry Offsets Database v2026-10, Berkeley Carbon Trading Project, University of California, Berkeley. https://gspp.berkeley.edu/berkeley-carbon-trading-project/offsets-database
