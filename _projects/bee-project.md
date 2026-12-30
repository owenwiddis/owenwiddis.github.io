---
title: "Kent County Bee Reporting Patterns"
categoryLabel: "SEAS · Spatial analysis"
category: gis
section: big3
summary: "Where do bee reports cluster in Kent County, Michigan, and do the same places stand out year to year?"
date_label: "EAS 543, Fall 2026"
tools: ["R", "Python", "ArcGIS Pro", "iNaturalist", "NLCD"]
role: "Team project with Claire Ye and Minhai Li (EAS 543 preliminary analysis)"
cover: /assets/covers/bee-project.png
github: https://github.com/owenwiddis/eas-543-beeconnectivity
year: 2026
sort_key: 202600
order: 3
---
Community science platforms like iNaturalist produce a lot of bee records, but where people report bees isn't the same as where bees are. For EAS 543, our team of three (Claire Ye, Minhai Li and me) asked where reports of three bee species cluster in Kent County, Michigan, and whether the same places stand out in different Augusts. The full report, code and data pipeline are in the [GitHub repository](https://github.com/owenwiddis/eas-543-beeconnectivity).

## Approach

- **Data.** Research-grade iNaturalist records of honey bees (*Apis mellifera*), common eastern bumble bees (*Bombus impatiens*) and eastern carpenter bees (*Xylocopa virginica*), for August 2023–2025 and August 2016–2026.
- **Grid.** Reports counted on a fixed 6 km hexagonal grid of 95 cells in an equal-area projection (EPSG:5070). Cells with zero reports were kept, since a zero means no report, not no bees.
- **Study areas.** Using NLCD land cover, we narrowed the county to a 58-cell urban focal area (**Urban 58**) and a 30-cell **Interior 30** whose neighbors all fall inside it, to check that results didn't depend on edge cells.
- **Statistics.** Global Moran's I to test for clustering, then Local Moran's I (LISA) to find where, with queen-contiguity weights, 999 permutations and Benjamini–Hochberg correction for multiple tests.

![Kent County and the fixed analysis extents. Shaded cells show Urban 58 and its Interior 30 subset.](/assets/bee/study_area.png)

## What we found

- **Reports are strongly clustered.** Global Moran's I was positive and significant in every August map, strongest in 2025, with reports concentrated around Grand Rapids and few in the agricultural north.
- **Only 2025 had significant local clusters.** After correction, August 2025 had five High–High cells county-wide, three of them in Urban 58, all in the Grand Rapids core. 2023 and 2024 had none.
- **More years sharpen the picture.** In Interior 30, pooling eleven Augusts (619 reports) left one High–High cell (122 reports) in the same core and two Low–Low cells to the north. The three-August window (353 reports) had none after correction.

![Bee reports in the Interior 30 cells, on a shared color scale. Left: August 2023–2025, with no significant cells. Right: August 2016–2026, with one High–High cell outlined in red and two Low–Low cells in blue.](/assets/bee/temporal_lisa.png)

## Takeaways and limits

The main cluster sits in the same place across windows, but our counts aren't adjusted for observer effort, so it most likely reflects where people record observations rather than where bees are. About 37% of Interior 30 records also have obscured coordinates, and the 6 km grid was chosen for data coverage rather than tested against other sizes.

The next step is normalizing bee reports by all iNaturalist insect reports in the same cell and month to separate observer effort from bee reporting, then testing land cover and park access as explanatory variables.

*We used ChatGPT and Claude to help write and debug code, restructure the repository, format the report and revise wording. Minhai ran the R analyses locally, and the authors are responsible for the final interpretation.*
