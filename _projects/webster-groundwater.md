---
title: "Groundwater Contamination Risk Analysis of Webster Township"
categoryLabel: "GIS · Environmental risk"
category: gis
section: gis
summary: "A weighted raster overlay combining soil texture, elevation variability, and proximity to water into a single contamination risk index for Webster Township."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "Spatial Analyst", "Raster overlay", "Focal statistics", "Distance accumulation"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/webster-groundwater.svg
cover: /assets/covers/webster-groundwater.png
year: 2026
sort_key: 202594
order: 6
---

## Objective

Identify areas of Webster Township most vulnerable to surface and groundwater contamination by building a raster-based risk index. The index combines three spatially continuous variables that each independently affect contamination risk: soil texture (percent sand, which governs percolation rate), elevation variability (a proxy for slope steepness, which affects lateral water movement), and proximity to surface water (which determines how much movement is needed for contaminated water to reach a stream, wetland, or lake).

## Method

Each variable started as vector or raster source data and had to be converted into a common raster format before it could be combined:

- **Soil texture**: joined the soils feature class to a look-up table on `SURFTEX` to translate nominal soil-type names into `PERSAND` (percent sand) values, then rasterized that field into `soilsGrid`.
- **Proximity to water**: rasterized streams and water/wetland land-use polygons separately, reclassified them into binary layers, unioned them together with a Boolean OR, and ran a Euclidean distance accumulation to produce a continuous distance-to-water grid.
- **Elevation variability**: ran Focal Statistics on the DEM with a 3×3 neighborhood and a Range statistic, producing a grid where each cell's value reflects how much elevation varies among its immediate neighbors — a proxy for local steepness.

All three grids were then stretched to a common 0–100 scale so they could be meaningfully combined, and the proximity-to-water grid was inverted (100 minus the stretched value) so that higher values consistently meant higher risk across all three layers, rather than mixing "higher = riskier" and "higher = safer" scales in the same overlay.

## NoData vs. zero

`NoData` in a raster grid represents the absence of any assigned value for a cell — it's used when a cell simply shouldn't carry any data at all. A cell value of `0`, by contrast, is a real, valid numerical value that participates in calculations like any other number.

That distinction matters directly for grid analysis: `NoData` cells are excluded from analytical calculations entirely, while `0` cells are treated as legitimate data points and factored in. This is exactly why the stream raster needed to be reclassified before use — when streams are first converted from vector to raster, every non-stream cell comes out as `NoData` rather than `0`. Left that way, combining the stream grid with another raster would propagate `NoData` into every one of those cells in the output, silently erasing information regardless of what the other layer's values were at that location.

`NoData` cells play a specific role in Euclidean Distance calculations too: distance is calculated *to* the nearest source cell, and `NoData` cells are never treated as valid source cells. In this lab, that meant deliberately reclassifying the water-features grid so non-water cells were `NoData` (not `0`) — making them the destinations that distance gets measured *to*, rather than starting points distance gets measured *from*.

## Weighting the composite index

The baseline weighting given in the lab was 40% soil, 20% elevation, 40% proximity to water. For the alternative weighting, I used:

```text
0.1 * soil_stre + 0.8 * DEM_stre + 0.1 * NearWetGrid
```

Pushing elevation variability up to 80% of the index visibly changed the output — the contour-like pattern from the DEM became dominant in the resulting risk surface. Conceptually, I wanted to see how far a single dominant risk factor would skew the final grid. It did make that effect obvious, but the result was less balanced than I expected going in: with soil and proximity-to-water both compressed to 10% each, it became difficult to see either of their contributions in the final map at all. That's a useful negative result in its own way — it shows how easily a composite index can end up effectively measuring just one input, even when the formula nominally includes three, if the weights aren't chosen carefully.
