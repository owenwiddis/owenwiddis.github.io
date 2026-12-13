---
title: "Stinchfield Woods: Data Creation, Topology, and Georeferencing"
categoryLabel: "GIS · Data creation"
category: gis
section: gis
summary: "Building a topologically validated land-cover and trail dataset for Stinchfield Woods from scratch — heads-up digitizing off an aerial photo, then georeferencing a hand-drawn trail map to make it usable."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "Topology rules", "Heads-up digitizing", "Georeferencing"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/stinchfield-landcover.svg
cover: /assets/covers/stinchfield-landcover.png
year: 2026
sort_key: 202596
order: 4
---

## Objective

The Nature Conservancy needed a usable GIS dataset of Stinchfield Woods — land cover and trails — for a project they're starting on the property. Nothing existed yet, so the job was to build it: create a topologically validated geodatabase, digitize land-cover polygons directly off an aerial photo, and pull a trail network out of a rough hand-drawn map by georeferencing it to match existing road data.

## Topology rules

Two topology rules were applied to the land-cover polygons: **must not have gaps** and **must not overlap**.

The overlap rule exists to prevent two polygons in the same feature class from claiming the same physical space. Without it, a dataset can end up with genuinely ambiguous geography — two different land-cover polygons both covering the same patch of ground, with no way to know which one reflects the "true" boundary in the real world. That kind of error typically comes from imprecise digitizing, especially when tracing adjacent polygons separately instead of using a shared-edge tool.

More broadly, skipping topology validation on polygonal data has real downstream consequences. Inaccurate or unclear borders between adjacent features is one — if two polygons overlap, there's no definitive boundary, which undermines anything built on top of the data later (area calculations, adjacency analysis, visual interpretation). Gaps are the other: an unintentional gap between polygons leaves a hole in the data with no assigned value at all, which silently breaks any analysis that assumes full coverage of the study area.

For the trail data specifically — lines rather than polygons — I'd apply different rules than the ones used here. **Must not overlap with** would help keep trail geometry distinct from property or restricted-area boundaries, so trails don't get digitized as crossing into space they shouldn't. **Must not intersect or touch interior** fits the nature of a trail network: trails are meant to be continuous point-to-point paths, and a segment crossing through the interior of another trail segment would represent a real inconsistency in what's supposed to be a simple connected network.

## Georeferencing and RMSE

The trail network didn't exist as GIS data — it existed as a hand-drawn map from a PhD student who knew the property, scanned into an image with no spatial reference at all, just rows and columns of pixels. Georeferencing was the process of anchoring that image to real coordinates by matching identifiable points (road intersections) on the scanned image to the same points on the existing `stinch_roads` layer, which does have a known projection.

RMSE (root mean square error) measures the average distance between the transformation's predicted point locations and their actual target locations — effectively the standard deviation of the residuals, where a residual is the gap between where a control point *should* land and where it actually does. In a georeferencing context, RMSE tells you, in real-world units (meters here), how far off the fit is on average. It's the direct measure of how positionally accurate the georeferenced image ends up being — critical to report alongside the resulting trail data, since anyone using it downstream needs to know how much spatial error is baked in before treating trail locations as precise.

## Questions for the Nature Conservancy

Before finalizing the map, I'd want to ask the project team two things: **What is the purpose of this map, and who's the intended audience?** and **Are there specific features within Stinchfield Woods they'd want highlighted?**

The audience question would shape the most decisions. If the map is meant for public use, I'd lean toward a simpler, more generalized design that foregrounds the trail network and keeps land-cover categories easy to scan at a glance. The second question would determine what gets emphasized rather than just included — if there's a specific area under consideration for restoration or maintenance, that's the detail the map needs to make legible, since the map's real value comes from being a working asset for whatever the Conservancy is actually trying to do with the property, not just a general-purpose reference.
