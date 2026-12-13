---
title: "Land Use, Roads, and Population Distribution in Washtenaw County"
categoryLabel: "GIS · Cartographic design"
category: gis
section: gis
summary: "A general reference map of Washtenaw County built around a specific cartographic problem: making land use, population, and roads all legible at once without any one layer drowning out the others."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "Graduated symbols", "Natural Breaks classification"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/washtenaw-land-use.svg
cover: /assets/covers/washtenaw-land-use.png
year: 2026
sort_key: 202598
order: 2
---

## Objective

Build a general reference map of Washtenaw County, Michigan showing land use, transportation, and population centers together, with land use given slightly more visual weight than the other two layers. The map needed to work as a reference document — legible at the full extent of the county, not a zoomed-in look at any one place — while still making population and roads readable on top of it.

## Color and symbology decisions

Land use, population, and roads are three fundamentally different kinds of data, and treating them the same way visually would make the map unreadable. The choice came down to which of color's three components — hue, value, and saturation — to vary for which layer.

Hue is the angle on the color wheel; saturation is how colorful a color is; value is how much white or black is mixed in. Holding value constant and varying hue is the right move for *categorical* data with no inherent order — land use classes are a good example, since agricultural, forest, and urban/residential aren't points on a scale, they're just different things. Varying hue while keeping value steady keeps every category feeling equally weighted.

Holding hue constant and varying value, by contrast, is the move for data that has magnitude — population density, elevation, anything where "more" and "less" matter. That's a natural fit for a choropleth, but it's also part of why population in this map is handled with graduated point symbols instead of color: size does the same job value would, without competing against the land-use hues underneath it.

In practice: land use got a full, distinct hue palette (blues for water, greens for forest types, tans and oranges for agriculture, grays for developed land) with no outlines, since land use is a gradient across the landscape without hard edges. Roads got a restrained two-tone scheme by classification (highways vs. county roads) so they'd read as connective tissue without competing with the land-use fill. Population got graduated red circles sized by 1990 population, which put location and magnitude in the same symbol without needing a second color channel.

## Classifying the population data

ArcGIS defaults to Natural Breaks (Jenks) for graduated symbols, but the assignment called for comparing that against Equal Interval and Quantile before choosing. I ended up sticking with Natural Breaks, using 4 classes.

The difference is entirely about where the method decides to draw the lines. Equal Interval was a poor fit here — Washtenaw's population values are heavily skewed toward a few large towns, so evenly-spaced breaks pushed almost every place into just two categories, collapsing most of the real variation. Quantile was somewhat better, but it forces an equal *count* of places into each class regardless of the actual value gaps, which meant most of the population range still got crushed into the top bin. Natural Breaks instead looks for the actual gaps in the data and draws boundaries there, which produced a distribution of symbol sizes that matched what the underlying numbers actually looked like — Ann Arbor and Ypsilanti visibly larger than Chelsea or Dexter, in proportion to their real population difference, rather than being arbitrarily grouped together or split apart.

Classification method isn't a cosmetic choice. A general reference map is trying to represent reality as it is, and the wrong method can flatten or exaggerate differences that are actually there — which matters more the more consequential the map's audience or use case is.
