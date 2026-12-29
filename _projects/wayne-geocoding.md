---
title: "Address Geocoding and Environmental Disparities in Wayne County"
categoryLabel: "GIS · Geocoding / environmental justice"
category: gis
section: gis
summary: "Geocoding EPA toxic-release facility addresses and comparing two different buffer methodologies to test whether minority populations in Wayne County face disproportionate exposure."
date_label: "EAS 531, Winter 2026"
tools: ["ArcGIS Pro", "Address geocoding", "Buffer & Intersect", "Census block-group analysis"]
role: "Coursework, EAS 531 Principles of GIS"
thumb: /assets/thumbs/wayne-geocoding.svg
cover: /assets/covers/wayne-geocoding.png
year: 2026
sort_key: 202590
order: 10
---

## Objective

Environmental justice research often hinges on a fairly direct spatial question: are hazards distributed evenly across a population, or do they disproportionately fall on specific communities? In this lab, I tested that question directly for Wayne County, Michigan, using EPA Toxics Release Inventory (TRI) facility addresses and Census block-group demographic data. More specifically, I investigated whether minority populations near TRI sites are exposed at a higher rate than the county's minority population as a whole, and tested whether the answer changes depending on how "nearby" is measured. I used the roads feature class from the Michigan GIS Open Data Portal to build an address locator and geocode the addresses. Combining the geocoded addresses with census data from the US Census Bureau, I described the racial composition of populations in proximity to the point data for facilities contained in the TRI.

## Geocoding Addresses

An address locator converts a text-based address into a georeferenced location the GIS can actually place on a map. Given a new address, the locator finds the matching street segment and interpolates roughly where along that segment the address should fall, giving previously non-spatial tabular data (like the TRI facility list) real spatial reference.

## Analysis 1: whole block groups

The first approach selected any census block group that intersected a one-mile buffer around the TRI sites, and then used that block group's *entire* population — regardless of how much of the block group's actual area fell inside the buffer.

| Group | Within buffer | % of buffer | Within county | % of county |
|---|--:|--:|--:|--:|
| Total population (POP2000) | 1,019 | 100% | 2,071 | 100% |
| White | 435 | 42.7% | 1,075 | 51.9% |
| Minority | 584 | 57.3% | 996 | 48.1% |

The comparison here already tells a fairly clear story. At the county level, white individuals make up the slight majority of the population (51.9%). But among block groups located near TRI facilities, that flips — minority residents make up 57.3% of the population, well above their 48.1% county-wide share. Aggregating up to whole block groups actually *understates* the finer-grained pattern somewhat, since it pulls in population from parts of a block group that may sit outside the actual one-mile buffer — but even with that dilution, the disparity is still large and clearly directional.

## Analysis 2: partial block groups by area

The second approach assumed constant population density within each block group, and used that assumption to intersect the census layer directly with the buffer geometry — estimating population only within the actual buffered area, rather than pulling in the population of entire block groups that merely intersect it.

| Field | New sum within buffer | Percentage |
|---|---|---|
| POP2000buff | 694 | 100% |
| WHITEbuff | 270 | 38.9% |
| MINORITY | 424 | 61.1% |

This method produces a noticeably larger disparity than Analysis 1 — 61.1% minority within the buffer, compared to 57.3% using whole block groups. The two methodologies differ in exactly the way that explains the gap: Analysis 1 counts the *entire* population of any block group that merely touches the buffer, which pulls in people who don't actually live within a mile of a TRI site and dilutes the estimate toward the block group's overall composition. Analysis 2 proportionally estimates only the population that falls within the buffer's actual boundary, based on each block group's area and density — a smaller, more targeted sample size, but one that depends entirely on the assumption that population is evenly distributed across a block group's full area, which is often not true in practice (people cluster near roads, water, or other amenities rather than spreading out uniformly).

I'd consider Analysis 2 more accurate specifically because it directly addresses the double-counting problem in Analysis 1 — proportionally "slicing" block groups to match the actual buffer geometry better represents what's really happening on the ground than counting everyone in a block group that only partially overlaps the risk zone. Analysis 1's whole-block-group approach systematically overcounts population beyond the intended one-mile radius, while Analysis 2's area-based approach at least attempts to correct for that, even with its own assumption of uniform density built in.
