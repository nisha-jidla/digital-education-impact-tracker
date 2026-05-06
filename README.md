# Digital Education Impact Tracker

A data and programme coordination dashboard built to demonstrate end-to-end impact tracking for international education programmes — from delivery logistics to donor reporting.

**[🔗 Live Demo](https://nisha-jidla.github.io/digital-education-impact-tracker)**

---

## Why I Built This

Working as a volunteer with [The Turing Trust](https://turingtrust.co.uk) gave me insight into how international programmes generate large amounts of operational data — deliveries, school reports, beneficiary feedback, grant submissions — that needs to be collected cleanly, analysed meaningfully, and communicated clearly to partners and donors.

This project is my attempt to build the kind of tool that would make that process more reliable and transparent. It is built entirely in HTML, CSS, and vanilla JavaScript — no frameworks, no backend — so it runs anywhere, instantly.

---

## What It Does

The tracker is a six-tab single-page application covering the full data lifecycle of an international education programme:

### 📊 Tab 1 — Overview
High-level programme dashboard showing:
- Key metrics: computers deployed, schools reached, students impacted, open data flags
- Monthly deployment trend chart vs target
- Regional progress bars showing % of annual target
- Auto-generated insight cards flagging what is on track, what needs attention, and what requires immediate action

### 📦 Tab 2 — Delivery Log
Operational tracking of school deliveries:
- Units dispatched vs units confirmed per school
- Delivery dates, partner contact names, regional breakdown
- Status tracking: Verified / Pending / Flagged / No Report
- Surfaces schools with missing or incomplete submissions

### 🔍 Tab 3 — Data Quality
Automated inconsistency detection with prioritised flags:
- **High priority**: zero confirmed units where dispatch was logged; duplicate school IDs; confirmed units exceeding dispatched units
- **Medium priority**: outlier beneficiary ratios (e.g. 420 students per computer vs regional average of 8); deliveries over 30 days old with no report
- **Low priority**: missing contact details
- Clear guidance on root cause investigation — not just correcting numbers, but understanding why errors occur

### 💬 Tab 4 — Beneficiary Feedback
Testimonial collection and management:
- Structured log of student, teacher, and school leadership testimonials
- Tracks which stories have been used in donor reports, grant applications, or website content
- Flags testimonials awaiting translation (e.g. Chichewa → English)
- Combines human stories with programme data for compelling impact communication

### 📋 Tab 5 — Data Collection Form
Partner-facing submission form with built-in guidance:
- Structured fields for school details, delivery confirmation, and beneficiary counts
- Inline hints explaining *why* each field matters and how to fill it accurately
- Step-by-step reporting guidelines for partners, written in plain language
- "Why This Data Matters" section connecting partner submissions to donor reporting and programme planning

### 📄 Tab 6 — Grant Reporting
Quarterly grant report builder:
- Programme outcome summary (computers deployed, schools reached, students impacted, e-waste diverted)
- Auto-drafted narrative combining quantitative outcomes with beneficiary stories
- Grant report checklist showing what is complete, in progress, and outstanding
- Designed to reduce the time spent manually compiling data from multiple sources

---

## Skills Demonstrated

| Skill | Where Shown |
|---|---|
| Data analysis | Overview tab — trend identification, regional comparison |
| Inconsistency detection | Data Quality tab — automated flags with severity logic |
| Dashboard design | All tabs — clean, scannable layout for non-technical users |
| Pattern identification | Insight cards — surfacing what the numbers mean |
| Clear recommendations | "On Track / Attention / Action Needed" insight panel |
| Improving data collection | Tab 5 — form design with partner guidance and field hints |
| Delivery coordination | Delivery Log tab — dispatch vs confirmation tracking |
| Feedback collection | Beneficiary Feedback tab — structured testimonial management |
| Grant reporting support | Grant Reporting tab — checklist and narrative summary |
| Partner communication | Data Collection tab — plain-language guidelines for partners |

---

## Technical Details

- **Stack**: HTML5, CSS3, Vanilla JavaScript
- **Charts**: Custom canvas-drawn chart — no Chart.js or external libraries
- **Fonts**: Fraunces (display), DM Mono (body) via Google Fonts
- **Deployment**: GitHub Pages
- **Dependencies**: None — single file, runs in any browser

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/nisha-jidla/digital-education-impact-tracker.git

# Open in browser — no build step needed
open index.html
```

Or visit the **[live demo](https://nisha-jidla.github.io/digital-education-impact-tracker)** directly.

---

## About the Data

All data in this project is **illustrative mock data** created to represent realistic programme scenarios — including edge cases such as missing reports, duplicate records, and outlier values. No real beneficiary data is used.

---

## About the Author

**Nisha Jidla** — DevOps & Cloud Engineer in transition, MSc Business Analytics (University of Stirling), ServiceNow Developer, and volunteer with The Turing Trust and DigiPals.

- 🌐 [nishajidla.co.uk](https://nishajidla.co.uk)
- 💼 [LinkedIn](https://linkedin.com/in/nishajidla)
- 🐙 [GitHub](https://github.com/nisha-jidla)

---

*Built in May 2026 as part of an ongoing portfolio of data and DevOps projects.*
