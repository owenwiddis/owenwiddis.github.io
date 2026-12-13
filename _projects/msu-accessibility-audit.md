---
title: "MSU Department of Theatre Accessibility Audit"
categoryLabel: "UX research · Accessibility"
category: ux
section: undergrad
summary: "A full WCAG accessibility audit and remediation across the college's website ecosystem."
date_label: "June 2022 – August 2024"
tools: ["WCAG standards", "Auditing", "WordPress CMS"]
role: "UI/UX Design and Research Intern, MSU College of Arts & Letters"
thumb: /assets/thumbs/msu-accessibility-audit.svg
cover: /assets/covers/spartan-accessibility-thing-p-500.png
year: 2022
sort_key: 202195
order: 5
---
A comprehensive accessibility audit of the MSU Department of Theatre's website, extended into a remediation effort across the entire College of Arts & Letters website ecosystem — dozens of academic sites on a shared WordPress CMS.

Audited pages against WCAG standards, documenting where contrast, semantic structure, alt text, and keyboard navigation fell short, then remediated the issues and raised the baseline across the broader site ecosystem.

## Process

With the scope of our site being quite large, auditing every single page would be unrealistic in a manageable time frame. Fortunately, pages are built from templates shared across all sites within our scope, so finding accessibility issues within those site-wide templates allowed for site-wide remediation. I audited the pages for [MSU's Theatre Department](https://theatre.msu.edu/) that received the most user traffic and the pages that seemed hardest to navigate:

- [MSU Department of Theatre Homepage](https://theatre.msu.edu/)
- [Faculty and Staff](https://theatre.msu.edu/faculty-and-staff/)
- [Summer Circle Theatre](https://theatre.msu.edu/sct-2/)
- 2022–2023 Season (now archived)
- [New Musical Laboratory](https://theatre.msu.edu/nml/)
- [Facilities](https://theatre.msu.edu/facilities/)

Severity standards were based on [Michigan State University's Accessibility Severity Scale](https://webaccess.msu.edu/tools/Prioritization_Guidance):

- **Level 4, Blocker** — prevents access to core processes or many secondary processes; causes harm or significant discomfort.
- **Level 3, Critical** — prevents access to some secondary processes; makes it difficult to access core processes or many secondary processes.
- **Level 2, Major** — makes it inconvenient to access core processes or many secondary processes.
- **Level 1, Minor** — makes it inconvenient to access isolated processes.
- **Level 0, Lesser** — a usability observation.

![Snippet from the Excel document used to perform the audit](https://owenwiddis.github.io/images/access-1.png)
*Snippet from the Excel document I used to perform the audit.*

I was tasked with developing a workflow and process for auditing these sites within the given timeframe. I ultimately opted to record and compare data in an Excel spreadsheet: each page had its own section, tested against each WCAG 2.0 Level AA guideline. Each guideline was recorded as pass or fail, with a severity rating and thorough notes describing the issue. This process was based on the workflow established by the initial audit conducted by MSU's Civil Rights Department.

## Findings and Remediation

This audit revealed multiple issues within the global site templates as well as the individual sites. Severity varied quite a bit, as did how easily each issue could be fixed — some could be resolved very quickly, while others opened the door to more complicated projects. For example, [WCAG Guideline 4.1.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/ensure-compat-parses.html), on parsing, requires that all HTML and CSS code be valid. Running the site's code through a validator turned up many errors in both, pointing to a much deeper underlying issue with the system that couldn't be easily remediated.

The majority of issues, though, traced back to the templated header present across every site in the ecosystem. While testing WCAG Guideline 2.4.7, I found that keyboard-tab focus was very unclear and difficult to follow. I diagnosed this as an issue with the responsive design: the keyboard could tab into the mobile menu even when that menu wasn't being displayed. This affected keyboard navigation directly, and also degraded screen-reader effectiveness, since it would read out the hidden mobile-menu items along with everything else. It was a critical issue, capable of causing real confusion and frustration for users — and because it lived in the shared header template, fixing it once resolved the problem across the entire site ecosystem at once.

![HTML Validator results for the Department of Theatre homepage](https://owenwiddis.github.io/images/validator-1.png)
*[HTML Validator](https://validator.w3.org/) results for the Department of Theatre homepage.*

## Design Philosophy and Takeaways

Accessibility matters to me both as a designer and as a person. Making sure that what I design, build, and create is available to anyone who wants to engage with it is an integral part of who I am — I've always loved creating things and sharing them with the world. When I began studying User Experience Design, I became aware of how inaccessible most of our digital and physical world actually is for a lot of people. Being able to play a part in making that world more accessible is something I'm honored to do.

Getting to work on and make real changes to a website that many people interact with daily was a genuinely valuable experience, and I look forward to doing similar work on other applications and interfaces going forward.
