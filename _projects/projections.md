---
title: "Projections and Coordinate Systems"
categoryLabel: "GIS · Cartography"
category: gis
section: gis
summary: "Six projections of the United States, one dataset, and a hands-on look at why no projection can preserve shape, area, and direction all at once."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "Tissot Indicatrix", "Datum transformations"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/projections.svg
cover: /assets/covers/projections.png
year: 2026
sort_key: 202597
order: 3
---

## Objective

Re-project the same US states dataset into six different coordinate systems — Lambert Conformal Conic, Albers Equal-Area, Mercator, Michigan GeoRef, unprojected geographic coordinates, and UTM — and compare how each one distorts shape and area. The exercise pairs two things: a conceptual pass through what projections and datums actually are, and a concrete demonstration of how much that choice matters using measured output, not just visual impression.

## Geographic vs. projected coordinates

Geographic coordinates are latitude and longitude — angular measurements defined by a location's relationship to the prime meridian. Projected coordinates are what you get after transforming that 3D spherical position into a 2D representation, with values measured in real distance units (meters, feet, km) from a defined origin. Projected coordinates are the ones that use a Cartesian system.

Geographic coordinates are useful for pinpointing *where* something is on Earth in the abstract. Projected coordinates are the better choice once you're working within a specific region, since they let you measure area, distance, and direction directly in the units you actually care about, rather than converting angular measurements every time.

## Identifying two mystery projections

Part of the lab involved reverse-engineering two unlabeled datasets from their spatial reference metadata alone:

- **mystery1**: Transverse Mercator
- **mystery2**: Lambert Conformal Conic

## Projection parameters: origin and distortion control

**Longitude of origin and central parallel** define where the x/y coordinate system's origin sits on the projected plane. Practically, this origin is usually placed south of the actual area of interest, so that every coordinate value in the region of interest comes out positive — easier to work with than a plane where some features fall into negative coordinate space (ESRI, 2020).

**False easting and false northing** serve a related purpose: they shift the coordinate origin specifically to avoid negative values appearing anywhere in the dataset, and can also be used to compress the overall range of the projected coordinate plane (ESRI, 2020).

*Reference: ESRI. (2020). Projection parameters. ArcGIS Desktop. https://desktop.arcgis.com/en/arcmap/latest/map/projections/projection-parameters.htm*

## Measuring area distortion directly

Rather than just eyeballing how distorted a projection looks, this part of the lab used a geodatabase's automatic `Shape_Area` recalculation: every time a feature is re-projected, ArcGIS updates its area in the new projection's units. That makes it possible to compare the *same* polygon's computed area across projections directly.

| Projection | Lower Peninsula of Michigan (m²) | Mainland Alaska (m²) |
|---|---|---|
| Albers Equal-Area | 106,887,771,339 | 1,428,919,953,085 |
| Lambert Conformal | 97,390,361,823 | 1,469,656,566,484 |
| Michigan GeoRef | 106,823,287,881 | 1,475,727,170,119 |
| Mercator | 101,596,751,251 | 3,948,582,152,143 |

The differences come from how much distortion each projection introduces at a given location, and where its distortion is minimized. Mercator is the clearest case: it's a conformal (shape-preserving) projection that badly distorts area far from its standard lines, and Alaska's high latitude puts it well outside Mercator's low-distortion zone — visible directly in the numbers, where Alaska's Mercator-computed area (~3.95 trillion m²) is roughly 2.7x its Albers Equal-Area value, despite representing the same physical land. Albers and Michigan GeoRef, by contrast, stay much closer to each other for both features, since both are built to minimize area distortion rather than trading it away for preserved shape or direction.

## Choosing a projection for my own research

My research interest going into this lab was storm prediction and hurricane warning systems. For that kind of work, I'd choose a conformal Mercator projection.

The reasoning is mostly about where hurricanes actually occur: most tropical storms form and travel in a band close to the equator. Mercator is specifically strong at representing accurate east-west movement near the equator, which is exactly the kind of directional accuracy that matters when the goal is tracking or forecasting a storm's path. For a different kind of storm-related question — something more localized, like mapping flood risk in a specific watershed — I'd actually switch to an equal-area projection instead, since that use case cares more about accurately representing the size of affected regions than about preserving direction over a large area. The right projection isn't fixed to a topic; it's fixed to what the specific map is trying to show.
