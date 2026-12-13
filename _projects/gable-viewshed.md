---
title: "Terrain and Viewshed Analysis of Gable Mountain"
categoryLabel: "GIS · Terrain / viewshed"
category: gis
section: gis
summary: "Building a TIN from contour and stream data, then running six viewshed analyses to determine visibility across Gable Mountain, Glacier National Park."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "3D Analyst", "TIN", "Viewshed analysis", "3D visualization"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/gable-viewshed.svg
cover: /assets/covers/gable-viewshed.png
year: 2026
sort_key: 202593
order: 7
---

## Objective

Build a triangulated irregular network (TIN) terrain model of the Gable Mountain quadrangle in Glacier National Park, then use that model — alongside the source DEM — to determine what's actually visible from six different observation points scattered across the landscape. The lab paired two different terrain data structures (TIN and raster DEM) against the same real question: line-of-sight visibility across mountainous terrain.

## How mass points and hard breaklines build a TIN

Mass points and hard breaklines carry different roles in constructing a TIN. Mass points — in this case, elevation values pulled from the contour lines — capture the elevation of the terrain surface and become the actual vertices of the TIN's triangles. Hard breaklines are linear features that also carry elevation, but represent abrupt, discontinuous changes in the surface rather than smooth variation — the streams data served this role here, ensuring the TIN's triangulation respects a real discontinuity in the terrain rather than smoothing over it. Mass points define *where* the triangle corners sit; hard breaklines define the edges the model isn't allowed to interpolate across. Together they let the TIN reflect both the general shape of the terrain and the sharp features embedded in it.

**Two other features that would benefit from being represented as breaklines: roads and buildings.** A road climbing a mountainside is often engineered with a slope that doesn't match the natural terrain around it — without a hard breakline, the interpolation would smooth across that engineered grade as if it were natural ground, effectively erasing the road's actual shape from the model. Buildings have the same problem in miniature: without a hard edge, a TIN would blend the sharp vertical jump between ground level and a rooftop's mass points into a gradual slope, when in reality that transition is close to instantaneous. In both cases, the hard breakline prevents the model from inventing a smooth transition where the real world has an abrupt one — which matters directly for anything relying on accurate slope, drainage flow, or line-of-sight calculations downstream.

## Viewshed results

Running the Viewshed tool against each of the six observation points, using the DEM with earth curvature corrections enabled, produced a few clear answers:

- **Viewpoint 4 is not visible from viewpoint 2.**
- **Viewpoint 4 has the largest visible viewshed** of the six — it sits on an elevated part of the mountain, which tracks with the result; more elevation generally means more unobstructed sightline across the surrounding terrain.

**Surface features like trees are not factored into this viewshed calculation.** The `gablemtn` input is a DEM (Digital Elevation Model), which represents only the bare shape of the ground — it has no information about what's sitting on top of it. To account for vegetation, buildings, or other surface obstructions, the analysis would need to run against a DSM (Digital Surface Model) instead, which does capture surface features. Getting that kind of data typically means remote sensing — LiDAR being the standard source for a DSM with enough resolution to represent individual trees or structures.

## Why go 3D at all

**A 3D view of a surface makes spatial relationships legible in a way a flat DEM can't.** A DEM displays elevation as color or shading — technically complete information, but humans are naturally worse at parsing multi-dimensional relationships when they're compressed into a 2D representation. Rendering the same terrain in 3D makes things like slope, ridgelines, and line-of-sight obstructions immediately apparent in a way that takes real interpretive effort to extract from a flat, color-coded elevation map.

That said, **3D display isn't strictly better** — it can actively hinder interpretation once multiple data layers are involved. Stacking several layers onto a 3D surface clutters the view and makes it harder to distinguish boundaries or individual features cleanly. There's also an unavoidable framing problem: a 3D scene is usually presented from one fixed viewing angle, especially in a static map output, and whatever angle gets chosen will hide some part of the terrain from the reader — a tradeoff a flat, top-down 2D map simply doesn't have to make.
