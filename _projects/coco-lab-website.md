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

## Background

I'm a stupid research assistant in the Conservation & Coexistence Research Group at the
University of Michigan School for Environment and Sustainability. The group
studies how people and wildlife share landscapes. When I started, the lab's site lived on Weebly,
where publications were static text, profiles were hard to update, and nothing
connected to anything else.

Live site: [coexistencegroup.com](https://coexistencegroup.com)

## What I built

### Migration

I moved the site to WordPress.com Business using a Hello Elementor child theme and
pointed the lab's existing domain at it by switching nameservers. This included
untangling a stubborn conflict where the old Weebly connection kept intercepting
traffic after the DNS change. 

### Data model

Content is stored as custom post types (publications, research topics, team
members, media mentions, and public engagement items) with Advanced Custom Fields, a WordPress plugin,
holding the details: authors, journal, DOI, abstract, research area, linked lab
members, and so on.

```php
$keywords_raw = get_field('research_keywords');
$keywords = $keywords_raw ? array_map('trim', explode(',', $keywords_raw)) : array();

foreach ($keywords as $keyword) {
    echo '<span class="keyword-tile">' . esc_html($keyword) . '</span>';
}
```

### Custom templates

I wrote eight PHP page templates: Our Team, individual profiles, Research Topics,
Publications, Media & News, Public Engagement, Where We Work, and Join Us. A few
details:

- **Publications:** live search plus filters by year, research area, and lab
  member, with expandable abstracts. Links from the Research Topics page open
  the publications list already filtered by topic (`?area=`).
- **Team:** members are grouped by role, with an alumni section that lists
  graduates and their research focus instead of using cards.
- **Profiles:** collapsible publication and media lists with a year filter.
- **Where We Work:** region sections with location tags and photo credits.
- **Homepage:** a shortcode plugin I wrote pulls the latest publications, plus
  an embedded interactive map of field sites.

## Working with the lab

I presented the site to the group and asked for decisions, not just opinions. The
feedback led to concrete changes: smaller profile photos, region tags and links
from the map to team profiles, a homepage updates section, and a plan for key
findings on each research topic.

To keep content current, I set up a Google Form for update requests (new
publications, bio changes, alumni updates) and am writing documentation so
another person can take over administration after I graduate.

## Accessibility

As someone who cares about accessible design, I'm treating this as ongoing work
and not a finished feature. I'm auditing the site for missing alt text and
screen-reader issues, and it isn't yet fully WCAG compliant. Fixing that, and
documenting how to keep it that way, is part of the handoff.

## Reflections

The main lesson was that content structure matters more than visual polish.
Because everything is built on a consistent data model, small features like
filtering by topic or linking a person to their papers were easy to add. The
harder parts were the less visible ones: working around plugin limits, debugging
CSS conflicts, and designing something other people can maintain.

### Future directions

- Link team members to regions and research topics so each page can list its people.
- Add a research highlights and lab updates feed.
- Add a datasets section built from the existing publication fields.
- Finish the accessibility remediation and write it into the maintenance guide.
