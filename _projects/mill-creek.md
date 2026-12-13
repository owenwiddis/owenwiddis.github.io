---
title: "Land Cover of Mill Creek Watershed (2001 vs. 2011)"
categoryLabel: "GIS · Change detection / watersheds"
category: gis
section: gis
summary: "Clip, buffer, union, and intersect operations chained together to quantify a decade of land-cover change across a Huron River tributary watershed — at the watershed level, the riparian buffer, and the sub-basin level."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "Clip, Buffer, Union, Intersect, Dissolve", "Excel"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/mill-creek.svg
cover: /assets/covers/mill-creek.png
year: 2026
sort_key: 202595
order: 5
---

## Objective

Mill Creek is a tributary of the Huron River running through western Washtenaw County. Land-cover change in a watershed — agricultural expansion, development, loss of forest or wetland — has direct downstream effects on stream ecology, so this lab used NLCD land-cover data from 2001 and 2011 to quantify exactly how the watershed changed over that decade, at three different scales: the full watershed, a 100-meter riparian buffer around the creek itself, and each of the five regional sub-basins individually.

## Clip, Union, Intersect, and Dissolve

Four overlay operations did most of the work in this lab, and it's worth being precise about what each one actually does to both the spatial and attribute data of the layers involved:

**Clip** trims one feature class down to the boundary of another. It changes the spatial extent of the input layer — cutting away anything outside the clip boundary — but doesn't add any new attributes; the output keeps the same attribute schema as the input, just with fewer or partial features.

**Dissolve** merges features that share a common attribute value into a single feature, removing the boundaries between them. Spatially, this collapses many polygons into fewer (or one); on the attribute side, it can aggregate numeric fields (sum, mean, etc.) across the merged features, but everything not explicitly aggregated is dropped from the output.

**Intersect** overlays two feature classes and keeps only the geometry that falls within both — spatially, input features get split wherever they cross the intersect layer's boundaries, and only the overlapping portions survive. On the attribute side, this is the one that fuses information: every output feature carries the combined attributes of both input layers, which is what makes it possible to ask questions like "how much agricultural land is in each sub-basin" in a single query.

**Union** is similar to Intersect but keeps everything from both inputs rather than only the overlap — all polygons from both layers are retained in the output, split along each other's boundaries, each carrying the combined attribute set. Where Intersect narrows to the shared area, Union preserves the full extent of both layers.

*Reference: ESRI. ArcGIS Pro tool reference — Pairwise Clip, Pairwise Dissolve, Union, Pairwise Intersect. https://pro.arcgis.com/en/pro-app/latest/tool-reference/analysis/*

## Watershed-wide change, 2001–2011

Units throughout are square feet. Without being told this directly, the units are found in the layer's spatial reference — checking the coordinate system of the clipped land-cover feature classes shows the projection's linear unit.

| Land Cover | 2001 acres | 2011 acres | % Change |
|---|---|---|---|
| Agriculture | 47,477 | 46,952 | -1.08% |
| Development | 10,972 | 11,502 | +4.83% |
| Forest | 16,720 | 16,643 | -0.46% |
| Non-Forested Vegetation | 461 | 506 | +9.76% |
| Water | 1,546 | 1,580 | -2.20% |
| Wetland | 14,907 | 14,890 | -0.11% |

The pattern here is developmental growth at the expense of natural land cover. Development increased by nearly 5% over the decade while agriculture, forest, and wetland all declined. Non-Forested Vegetation grew by the largest margin of any category — proportionally larger even than development — which is a plausible signal of logging or land being cleared in preparation for further development rather than a category shift with an obvious natural cause.

## The riparian buffer

Restricting the same land-cover comparison to a 100-meter buffer around Mill Creek itself — the zone most directly connected to the stream's ecological health — shows agriculture as the dominant land cover in both years, but a smaller and slightly different pattern of change than the watershed as a whole:

| Land Cover | 2001 acres | 2011 acres | % Change |
|---|---|---|---|
| Agriculture | 3,829 | 3,801 | -0.73% |
| Development | 1,019 | 1,054 | +3.4% |
| Forest | 1,104 | 1,095 | -0.75% |
| Non-Forested Vegetation | 34 | 34 | 0% |
| Water | 243 | 243 | 0% |
| Wetland | 2,154 | 2,155 | +0.07% |

Development still shows the largest percent increase within the buffer, consistent with — though smaller in magnitude than — the 4.83% increase across the full watershed. That agriculture remains the predominant land cover directly along the creek in both 2001 and 2011 is worth flagging on its own: agricultural land immediately adjacent to a waterway carries real implications for runoff and stream health, independent of whether its share is shrinking slightly over time.

## Agricultural land by sub-basin

Intersecting the land-cover layers with the watershed's five sub-basins isolates agricultural area at a finer spatial resolution than the watershed-wide numbers allow:

| Basin | 2001 acres | 2011 acres | % Change |
|---|---|---|---|
| 1 | 9,294 | 8,953 | -3.67% |
| 2 | 7,445 | 7,370 | -1.00% |
| 3 | 10,658 | 10,650 | -0.08% |
| 4 | 13,611 | 13,574 | -0.28% |
| 5 | 6,468 | 6,415 | -0.82% |

Basin 4 had the most agricultural land in both years, holding its position as the watershed's dominant agricultural sub-basin despite a slight decline. Basin 1, meanwhile, saw the steepest drop of any sub-basin at -3.67% — well above the -1.08% agricultural decline seen watershed-wide — making it the clearest hotspot of agricultural land conversion over the decade, even though it isn't the basin with the most farmland overall.
