---
title: "Kent County Bee Reporting Patterns"
categoryLabel: "SEAS · Spatial analysis"
category: gis
section: big3
summary: "Where do bee reports cluster in Kent County, Michigan, and do the same places stand out year to year?"
date_label: "EAS 543, Fall 2026"
tools: ["R", "Python", "ArcGIS Pro", "iNaturalist", "NLCD"]
role: "Team project with Claire Ye and Minhai Li"
cover: /assets/covers/bee-project.png
github: https://github.com/owenwiddis/eas-543-beeconnectivity
year: 2026
sort_key: 202600
order: 3
---
Community science platforms like iNaturalist produce a lot of bee records, but where people report bees isn't the same as where bees are. This project asks where reports cluster in Kent County, Michigan, and whether the same places stand out in different Augusts.

## Approach

We used research-grade iNaturalist records for three species: honey bee, common eastern bumble bee, and eastern carpenter bee. Reports were counted on a fixed 6 km hexagonal grid of 95 cells. We tested for spatial autocorrelation with global and local Moran's I (row-standardized queen weights, 999 permutations, Benjamini–Hochberg correction).

NLCD 2025 land cover let us define two study areas: an "Urban 58" set of cells around Grand Rapids and an "Interior 30" subset, shown in the map above.

Our hypothesis was that reports would be positively autocorrelated and concentrated in the urbanized areas near Grand Rapids.

## Findings

- Across the 2023–2025 August data, only 2025 showed local High–High clusters after correction: five countywide and three in the Grand Rapids study area.
- In a November snapshot covering eleven Augusts, one interior cell was High–High and two were Low–Low. That High–High result is sensitive to which snapshot of the data you use.
- One observer made 66 of the 123 reports in cell 38. Under all four counting rules we tested, that cell stayed above the 0.05 threshold.

## Limitations

Observer effort is uneven, and 230 of 619 records in the November data have publicly obscured coordinates. Edge effects matter at the county boundary, we used a single land-cover layer for every year, and we don't know true bee population density. Reporting patterns tell us about people as much as bees.

## Tools and data

Analysis was done in R (sf, spdep, dplyr, tidyr, ggplot2), with Python for downloading and clipping data and ArcGIS Pro for the study-area map. Data came from iNaturalist, the 2024 TIGER/Line county shapefile, and NLCD 2025. We used ChatGPT and Claude for coding help, and we reviewed and tested all AI-assisted code ourselves.
