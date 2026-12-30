---
title: "Conservation & Coexistence Lab Website"
categoryLabel: "Web development · Information architecture"
category: web
section: big3
summary: "Migrated a research lab's website from Weebly to WordPress and rebuilt it around structured data, so a publication or profile is added once and appears everywhere it belongs."
date_label: "Summer–Fall 2026"
tools: ["WordPress", "Elementor", "PHP", "Advanced Custom Fields", "JavaScript", "CSS", "Yoast SEO"]
role: "Lead developer and site administrator"
thumb: /assets/thumbs/icon-coco.svg
cover: /assets/covers/coco-cover.png
featured: true
year: 2026
sort_key: 202699
order: 2
---

When I joined the Conservation & Coexistence Research Group at the University of
Michigan School for Environment and Sustainability, the lab was doing fascinating work
on how people and wildlife share landscapes. Its website made that hard to see. The
site lived on Weebly, where publications were static text, profiles were hard to
update, and nothing connected to anything else. If you found a paper you liked, there was
no easy way to get from it to the person who wrote it or to the rest of their research.

I took on the job of rebuilding it.

Live site: [coexistencegroup.com](https://coexistencegroup.com)

## Starting with structure

Moving the site to WordPress was the straightforward part. The bigger question was how
to organize a lab's worth of people, papers and projects so that they made sense
together.

So before designing pages, I worked on the content itself. Publications, research
topics, team members, media mentions and public engagement each became their own type of
content, with fields for details like authors, journal, research area and linked lab
members. A new paper could then be entered once and show up everywhere it belonged: in
the publications list, under its research topic, and on the profile of each lab member
who worked on it.

## Building around how people explore

With that in place, I wrote eight custom PHP templates, each built around what a visitor
might want to do. Someone curious about a research topic can click through to a
publications list already filtered to it. Someone looking for a specific paper can
search, or narrow the list by year, research area or lab member. Someone who wants to
know where the work happens can explore an interactive map of field sites on the
homepage, or read about each region on its own page.

Alumni needed a different approach. They get a simple list of graduates and what
they studied, so their work stays part of the lab's story.

## Bringing it to the lab

Then I presented the site to the group. I asked for decisions, not just opinions, and
the conversation changed the site. Profile photos got smaller. The map gained region
tags and links to team profiles. The homepage got an updates section, and we made a plan
to add key findings to each research topic.

It also made me think about what happens after I graduate. A site only one person can
run will eventually go stale, just like the old one. I set up a Google Form so lab members
can send in new publications and bio changes, and I'm writing documentation so the next
person can take over.

## What's still in progress

I care a lot about accessible design, so I want to be upfront that the site isn't fully
WCAG compliant yet. I'm auditing it for missing alt text and screen reader issues, and
both the fixes and a guide to keeping it accessible will be part of the handoff.

I'd also like to connect team members to the regions and topics they work on, add a feed
for research highlights, and create a datasets section from the publication information
we already have.

## What I learned

I came in thinking about how the site should look, and I left thinking about how it
should be organized. Once the structure was right, features like topic filters and links
between people and papers were easy to add. The hard parts were the ones nobody sees:
working around plugin limits, untangling CSS conflicts, and building something that
other people can maintain without me.