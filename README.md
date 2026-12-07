# Project 03 — F1 Performance Dashboard (Power BI)

**File:** `F1-Analysis-1950-2024.pbix` (existing; kept outside this repo — 6 MB binary)

**What it is:** a single-page Power BI report over 75 seasons of Formula 1 results — 26,759 race entries, 1,125 races (1950–2024), 861 drivers and 16 model tables. Driven by six slicers, with KPI cards, a season points trend, a top-drivers table, DNF reasons, and completion/accident gauges.

**Why it is in the portfolio:** it is the Power BI / DAX evidence. It shows a working model, advanced DAX (`LOOKUPVALUE` + `SELECTEDVALUE` + `TOPN` for dynamic driver profiles), and visual design.

**Read the review before showing it:** [POWERBI_F1_REVIEW.md](../../POWERBI_F1_REVIEW.md)

The review covers:
- two metrics that are currently wrong (DNF reasons include `Finished`; completion rate counts lapped-but-classified drivers as failures),
- two gauges stacked on the same coordinates,
- unlabelled KPI cards,
- inconsistent sprint-points handling between points and wins,
- model naming (`res` is actually circuits; `drivers - Copy` duplicates drivers),
- and a 30-minute design pass to make it interview-grade.

## How to present it after the fixes

1. Export a PNG of the page (File → Export → PDF, or a screenshot) and put it at the top of this README.
2. Add a one-paragraph "what this answers": *which drivers and constructors are strongest once era, reliability and points-system changes are accounted for.*
3. Be ready to defend the metric definitions — that is the part interviewers care about.
