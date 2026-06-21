# Holocene Volcanoes — Geospatial Data Analytics & Statistical Modelling

Geospatial and statistical analysis of global volcanic activity during the Holocene epoch, combining thematic mapping with permutation-based hypothesis testing to identify spatial patterns and tectonic elevation differences.

## Context

MSc in Statistics & Data Science, University College Dublin. The analysis uses the [Global Volcanism Program (GVP) dataset](https://volcano.si.edu/volcanolist_holocene.cfm) from the Smithsonian Institution — one of the most authoritative sources on global volcanic activity — covering 1,229 Holocene volcanoes with geological, geographic and eruptive characteristics.

## What it does

### Part 1 — Exploratory Analysis

- Data quality assessment: missing values, empty strings, and duplicate volcano names investigated and resolved.
- Distributions of elevation, tectonic setting, volcanic region, dominant rock type and eruption frequency examined; historical eruption patterns aggregated by century.

### Part 2 — Geospatial Mapping (`sf` + `tmap`)

- **Thematic maps** of global volcano distribution overlaid on natural earth boundaries.
- **Faceted maps** by tectonic setting and volcanic region group.
- **Choropleth maps** by country (volcano count per country derived from coordinate-to-polygon spatial join using `sf`).

### Part 3 — Statistical Testing

Custom S3 class `tecto_perm` implementing permutation tests for elevation differences between tectonic zones (5,000 permutations each):

| Comparison | Result |
|---|---|
| Subduction vs. Rift zone | **p < 2×10⁻⁴** — subduction volcanoes significantly higher |
| Rift zone vs. Intraplate | **Significant** — intraplate volcanoes at higher elevations |
| Subduction vs. Intraplate | p = 0.38 — no significant difference |

## Tech stack

| Layer | Tools |
|---|---|
| Language | R (Quarto document) |
| Geospatial | `sf`, `tmap`, `rnaturalearth` |
| Data wrangling | `dplyr`, `tidyr`, `purrr` |
| EDA | `skimr`, `ggplot2` |
| Reproducibility | Quarto PDF report |

## Data

Data publicly available from the [Smithsonian Global Volcanism Program](https://volcano.si.edu/volcanolist_holocene.cfm). The file `GVP_Volcano_List_Holocene.csv` (downloaded December 2025) is included in `data/`.
