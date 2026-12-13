---
title: "Stinchfield Woods Hiking Map"
categoryLabel: "GIS · Cartography / QGIS"
category: gis
section: gis
summary: "First real project in QGIS — joining land-cover codes to their names, running zonal statistics against a DEM, and building a hiking map with an elevation inset, as a hands-on comparison to a semester of ArcGIS Pro."
date_label: "EAS 531, Winter 2026"
tools: ["QGIS", "Zonal statistics", "Vector/raster clipping", "Table joins"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/stinchfield-hiking.svg
cover: /assets/covers/stinchfield-hiking.png
year: 2026
sort_key: 202592
order: 8
---

## Objective

Move the same Stinchfield Woods property from ArcGIS Pro into QGIS — an open-source alternative that doesn't require an institutional license — and use it to answer a real question about the property using an actual analysis pipeline: clip land-cover and elevation data down to the property boundary, join a classification-code table to get readable land-cover names, run zonal statistics to pull elevation values per polygon, and build a finished hiking map with an elevation inset.

## Largest polygon by land cover

After joining the Michigan LCLU classification table to the clipped land-cover layer and calculating polygon area in hectares, the largest single polygon within the Stinchfield Woods property is **Broadleaf Forest, at 131.650 hectares** — by a clear margin the dominant single patch on the property.

## Elevation by land cover

Running Zonal Statistics against the property DEM, keyed to each land-cover polygon, surfaces a different kind of pattern: **the polygon with the lowest mean elevation is Mixed Coniferous Forest**, with a minimum of 265.136 m, a mean of 266.566 m, and a maximum of 268.091 m. The tight spread between min and max (under 3 meters) suggests this particular polygon sits in a fairly flat low-lying area rather than spanning a slope — consistent with mixed coniferous stands often occupying lower, wetter ground on this kind of property.

## ArcGIS Pro vs. QGIS

Between the two, I prefer ArcGIS Pro — but QGIS is worth learning regardless, especially since Esri licensing goes away after graduation. Plenty of organizations don't pay for the Esri license at all and rely on QGIS as their primary GIS software, so it's not really optional knowledge.

The biggest difference I noticed is the interface: ArcPro's is cleaner and more polished, and the overall user experience felt more enjoyable throughout the lab. Functionally, the most noticeable gap showed up in the map layout workflow — ArcPro caches layout content in memory, which meant I had to explicitly lock layers before adding the DEM, something that tripped me up at first. There's a real tradeoff there: not needing a separate map frame for every layout view is convenient, but it also means the layout doesn't live-update as the main map changes, unlike QGIS's more direct connection between project and layout. Neither approach is strictly better — it's a different set of defaults to learn, and having used both now makes me more confident I could pick up whichever one a given job or organization actually uses.
