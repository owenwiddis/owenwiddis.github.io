---
title: "WildVE: Validating AI Models for Wild Tiger Behavior"
categoryLabel: "Conservation research · Machine Learning · Data Management"
category: conservation
section: big3
summary: "Evaluating how well AI wildlife detection models perform on tiger video, from labeling nearly 4 million frames to building the QA tooling and writing the manuscript."
date_label: "June 2025 – Present"
tools: ["R", "Python", "Pandas", "AI video identification"]
role: "Research Assistant and co-author, Conservation & Coexistence Research Group, UM SEAS"
thumb: /assets/thumbs/tiger-behavior-research.svg
cover: /assets/covers/tampa-tiger.jpeg
featured: true
year: 2025
sort_key: 202499
order: 1
---
Camera traps and field cameras produce far more wild tiger video than any group can review by hand, and AI tools are increasingly used to sift it. But most evaluations of those tools don't test them under the conditions that make wildlife hard to detect in the field: low light at night and animals partly hidden by vegetation. This project tests how well detection models actually hold up, using zoo footage of tigers (*Panthera tigris*) where we can control and compare conditions. It is a project of the Conservation & Coexistence Research Group at the University of Michigan School for Environment and Sustainability, led by Amelia Zuckerwise, PhD Candidate.

The study evaluates general-use, wildlife-specific and tiger-specific detection models using Wildlife Video Extractor (WildVE), a video-enabled tool for running these models on footage. Our team manually labeled nearly 4 million frames to serve as ground truth. We found that performance drops sharply at night and when animals are partly hidden, which suggests automated monitoring could miss tigers in exactly the conditions where they are hardest to see. The paper is in progress, so I'm keeping detailed methods and results off this page until it's published.

## My role

- **Behavior labeling.** I labeled about half of the footage, building the ground-truth dataset that every model is scored against.
- **Quality-control tooling.** I wrote the scripts we used to check agreement between the two observers' labels (details below).
- **Manuscript.** I'm currently writing the manuscript with the team, including figure captions and the discussion.

## Checking the labels

Before using the labels as ground truth, we wanted to find where our two observers disagreed. This motivated me to build a quality assurance pipeline for our data.

**1. Measuring disagreement in R.** The first script loops through every pair of observer exports, uses regex to match each pair to its video, and compares how many labeled rows each observer produced. The percent difference in row counts puts each video into a bin: under 10% is low disagreement, 10–50% is medium, and over 50% is high. It exports the results to a spreadsheet and plots the distribution, which is right-skewed with most videos in the low bin. That gave us a map of where the problems were.

**2. Finding the exact moments in Python.** Using the spreadsheet alone meant comparing CSVs by hand, which was slow. So I wrote a second script in Python with Pandas, which handles the start/stop interval format in our exports more easily than R. It converts each observer's START/STOP rows into timed events, then matches events between the two observers when their intervals overlap within a two-second tolerance. Each candidate pair is classified as a full match, a timing mismatch (the boundaries differ by more than the tolerance), or an event only one observer recorded.

The script writes a CSV for each video plus a summary spreadsheet. Each flagged event comes with a review window in seconds, so a reviewer can jump straight to that part of the video instead of scrubbing through hours of footage.

## Making review manageable

The summary spreadsheet groups discrepancies by video and sorts them by percent difference, with the number of disagreements and each observer's row count for context. We added columns for assigning each video to a reviewer and tracking completion, and another for questions that need the principal investigator's call. The review was split evenly between two observers, each taking about half of the videos.  
