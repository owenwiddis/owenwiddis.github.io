---
title: "Least Cost Model: Many Glacier Hotel to Going-to-the-Sun Road"
categoryLabel: "GIS · Routing / terrain"
category: gis
section: gis
summary: "Building an automated ModelBuilder pipeline to route a proposed hiking trail through Glacier National Park by cost — not distance — accounting for slope, vegetation cover, and stream crossings."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "ModelBuilder", "Cost distance analysis", "Raster reclassification"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/least-cost.svg
cover: /assets/covers/least-cost.png
year: 2026
sort_key: 202591
order: 9
---

## Objective

Acting as a GIS technician for the National Park Service, the task was to plan a new hiking trail connecting Many Glacier Hotel to the Going-to-the-Sun Road in Glacier National Park. The route needed to be short, hikeable, and safe — safety here meaning open enough sightlines that hikers can see and be seen in grizzly and wolverine habitat. The most direct route (a straight line) ignores the fact that terrain isn't uniform: steep slopes, dense brush, and streams all make some paths far more costly to traverse than others, even when they're geometrically shorter. The whole lab was built around ModelBuilder, automating the pipeline from raw elevation/vegetation/stream data through to a single optimal path.

## Why square the slope values

I squared the slope grid's values before combining it into the total cost surface to give disproportionately more weight to steeper terrain. Steep slopes aren't just somewhat harder to hike than gentle ones — they're *much* harder — so a linear cost scale would understate how much a truly steep section should be avoided relative to a mildly sloped one. Squaring the values makes the cost penalty grow faster than the slope itself, which better reflects how quickly a hike gets genuinely difficult as grade increases.

## Why reclassify the land-cover layer

The vegetation raster started as 13 categorical land-cover classes with no inherent cost meaning attached to their numeric codes. Reclassifying assigns each class an actual travel-cost value based on how easy or safe it is to move through — for example, water and glaciers get the maximum cost (100) since they should be avoided outright, while sparse meadow gets a very low cost (5) since it's easy to both hike and see through. This step is what turns a purely descriptive land-cover map into something the cost-surface math can actually use: a numeric surface where every value in the raster directly participates in the analysis instead of just labeling a category.

## How accurate is each grid, really

**Slope grid**: least accurate of the three, mainly because of the squaring transformation. Hiking difficulty doesn't scale with slope in a perfectly quadratic way — squaring is a reasonable approximation of "steeper is disproportionately worse," but it's still an approximation, and there's real nuance between the model and what a hiker actually experiences on a given grade.

**Vegetation grid**: somewhat more accurate, since some categories have genuinely unambiguous costs — water and glaciers are things the model should definitively avoid, and that judgment isn't really in question. The uncertainty is more in the middle categories, where "how hard is this specific brush to push through" is a judgment call baked into a single number.

**Streams grid**: also reasonably representative of reality, since the high cost assigned to stream cells directly reflects something hikers genuinely want to avoid — crossing water. 

Taken together, each grid captures a real piece of the landscape's actual difficulty, but none of them (nor their combination) can fully capture ground truth. A cost surface is always a simplification of a much messier reality.

## What distance accumulation actually calculates

The Distance Accumulation operation calculates the cumulative cost of traveling from every cell in the grid back to a defined source — in this case, the road (`sunrd`). The `total` cost surface (the combined slope/vegetation/stream cost grid) determines how expensive it is to move through each individual cell, while `sunrd` supplies the source location that all that accumulated cost is measured relative to. The output shows, for any cell in the study area, how costly it would be to reach the road from that point — plus which direction to travel to make that trip as cheaply as possible.

**The `cost` output raster** represents that accumulated travel cost from every cell back to the road — effectively a surface of "how expensive is it to get from here to the destination." **The `direction` output raster** records, for each cell, which direction to move next in order to continue following the cheapest possible route toward the source. Together, the two rasters are what `Optimal Path As Line` uses to trace an actual line: the cost surface tells it how far the best route to the hotel actually costs, and the direction surface tells it exactly which way to go at every step to build that path from the road back to Many Glacier Hotel.

## Defending and critiquing the resulting path

The model's proposed route generally follows lower-elevation valley terrain rather than crossing high ridgelines, which lines up well with the goal of keeping the trail safe and accessible in grizzly and wolverine habitat — steep exposed ridgelines would be both harder to hike and worse for sightlines. That's a real point in the route's favor.

That said, the path does cross several streams along the way, which the model didn't fully avoid despite streams carrying a high cost — crossing water means bridge construction, which adds real cost and safety risk that isn't reflected anywhere in this analysis. There's also a data-currency problem: the land-cover data underlying the cost surface dates to 1994, so actual vegetation on the ground today could look meaningfully different from what the model assumes, undermining the accuracy of the vegetation-cost layer specifically. And the model doesn't account for constraints that matter in the real world but were never part of the input data — cliffs, private land boundaries, or existing trail infrastructure that a real trail-planning decision would need to weigh alongside cost alone.
