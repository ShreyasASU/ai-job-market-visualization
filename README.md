# AI Job Market Visualization — Scrollytelling Data Story

> This repository is a personal public portfolio version of a collaborative course project. The original project was completed by a team in a private class repository. This version is shared to demonstrate my understanding, contributions, and ability to explain the workflow. Course-submission documents and private class references have been removed.

## Overview

This project explores the debate around whether artificial intelligence creates more jobs than it displaces. It uses interactive D3.js visualizations to communicate labor-market patterns such as AI adoption, automation risk, job-growth projections, industry impact, startup formation, and country-level AI trends.

The site is structured as a scrollytelling experience with two views:

- **AI creating jobs**: focuses on job growth, AI startup activity, industry opportunity, and positive labor-market signals.
- **AI disrupting jobs**: focuses on automation risk, job displacement, country-level adoption patterns, and affected industries.

## My Focus

- Built and refined interactive D3.js visualizations using SVG, scales, tooltips, and custom layouts.
- Worked on visual analytics for AI adoption, automation risk, job creation, and job displacement patterns.
- Contributed to scrollytelling flow, user interaction, and project integration across multiple visualizations.
- Helped translate multiple AI labor-market datasets into recruiter-friendly visual insights.

## Tech Stack

- HTML, CSS, JavaScript
- D3.js v7
- Bootstrap
- SVG-based visualization
- Interactive scrollytelling and visual analytics

## Repository Structure

```text
.
├── index.html                         # Landing page
├── index2.html                        # Job-creation scrollytelling page
├── index3.html                        # Job-disruption scrollytelling page
├── css/                               # Shared styling
├── js/                                # D3 visualizations used by the pages
├── img/                               # Static image assets
├── *.js                               # Additional visualization modules
├── *.csv / *.json                     # Public data files used by the visualizations
└── README.md
```

## How to Run Locally

Because the project loads CSV/JSON files in the browser, use a local server instead of opening the HTML file directly.

### Option 1: VS Code Live Server

1. Open this folder in VS Code.
2. Install the **Live Server** extension if needed.
3. Right-click `index.html` and choose **Open with Live Server**.

### Option 2: Python local server

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Notes for Reviewers

- This is a portfolio-safe version of the project, not the original private class repository.
- The original team/class labels have been removed from the public-facing interface.
- The project remains a collaborative project; this README highlights my individual focus and contributions.
- Datasets are included only as project visualization inputs. If you reuse this repository, verify dataset licenses and cite original data sources appropriately.

## Resume Description

**AI Job Market Visualization — Scrollytelling Data Story** *(D3.js, JavaScript, SVG, Data Visualization)*  
Built interactive D3.js visualizations using custom SVG layouts, radial charts, scatter plots, and hover tooltips to explain AI's impact on job creation, job displacement, and automation risk.
