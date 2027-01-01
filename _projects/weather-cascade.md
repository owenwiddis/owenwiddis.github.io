---
title: "Extreme Weather Cascade Explorer"
categoryLabel: "Network analysis · Natural hazards"
category: gis
section: big3
summary: "A Python tool that links 16 years of California disasters into a network, to show how a drought, fire or flood may have set up the next one."
date_label: "SI 507, May 2026"
tools: ["Python", "NetworkX", "Streamlit", "pandas", "NOAA Storm Events"]
role: "Final project, SI 507"
cover: /assets/covers/weather-cascade.png
github: https://github.com/owenwiddis/si507-final-project
year: 2026
sort_key: 202599
order: 1.5
---
In December 2017, the Thomas Fire burned through the hills above Santa Barbara. A month later, heavy rain sent those hillsides down into Montecito and killed 21 people. In NOAA's storm database, the fire and the debris flow are separate rows with nothing connecting them.

I wanted to see what that data would look like if it were connected. This tool turns California's disasters into a network, where each event can link to the ones it may have helped cause.

## How events are linked

One event links to a later one when three things are true:

- **The types fit.** Drought can lead to wildfire, and wildfire can lead to debris flows and floods.
- **The timing fits.** A burned hillside, for example, can stay unstable for about two years.
- **They're close.** Some part of each event is within 150 km of the other.

Each link also gets a weight, so a severe fire close by counts for more than a small one far away. A dashboard lets you filter events by type, year and severity, and look for a path between any two disasters.

## Getting the data right

Most of the work was in the data. NOAA doesn't give coordinates for wildfires, droughts, heat or wind, so I placed those events using National Weather Service forecast zones. Zone numbers have changed over the years, which meant matching them by name as well as number.

NOAA also files one row for every county or zone an event touches, so a single fire can show up a dozen times with its deaths repeated on each row. Merging those turned 17,077 rows into 5,788 events.

## What it shows

The tool found 44,356 possible links. To check whether they meant anything, I looked at disasters with a known story. Of the 21 links into the Montecito debris flow, the strongest was the Thomas Fire.

![Bar chart of the strongest links into the 2018 Montecito debris flow. The Thomas Fire is highest at 0.36, followed by the Whittier Fire at 0.27 and the Alamo Fire at 0.24. The next five fires are all about 0.11 or lower.](/assets/cascade/montecito-links.png)

It also connects the 2018 Camp Fire to debris flows in Butte County that began 20 days after the fire started.

## What it can't show

A link means one event could have led to another, not that it did. 150 km is a wide radius, so many links are coincidence, and the weights matter more than the count. Severity also depends on what NOAA recorded: the Thomas Fire is listed with $0 in damage, so it scores only 5 out of 100.

Next, I'd like to compare these links against random chance and replace forecast zones with real fire boundaries. That would show which patterns hold up well enough to help someone plan for what comes after a fire.

*I used Claude to help debug and rewrite the data loading, test the tool and draft this page.*
