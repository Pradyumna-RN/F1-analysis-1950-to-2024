# Formula 1 Analysis (1950-2024)

![F1 Performance Dashboard](assets/dashboard.png)

Power BI dashboard exploring 75 seasons of Formula 1 across drivers, constructors, circuits and race outcomes. Built on a 15-table data model covering 1,125 races and 26,759 race entries.

**[View the live Power BI report](https://app.powerbi.com/links/htK6WPnxWH?ctid=7b887c76-d8d8-4448-9bf5-a51820345eb4&pbi_source=linkShare)**

**Tools:** Power BI Desktop (PBIP project format), Power Query (M), DAX (15 measures), TMDL semantic model

## Key findings

1. **Retirements have fallen sharply since the 1980s.** Retirement rate (retired / starters) peaked at 54.6% in the 1980s (48.7% in the 1950s) and fell to 14.0% in the 2020s.
2. **Pole position is a big advantage.** The pole sitter won 42.8% of races (481 of 1,125), and 63.6% in 2023 (14 of 22). Win rate drops steeply for lower grid slots.
3. **Most retirements are mechanical.** Among starters who retired, Engine (2,026) leads, followed by Accident (1,062) and Collision (854).

> Note on the points trend: the sharp rise in driver points in the 2000s, and especially after 2010, reflects scoring-rule changes, not just better performance. Use wins or share-of-points views for cross-era comparisons.

## Questions this dashboard answers

- How have retirement rates changed over the decades?
- Which drivers and constructors dominated their eras?
- How much do scoring-system changes distort "points" comparisons across eras?
- How much does starting position (especially pole) matter for winning?
- How do teammate qualifying battles and pit-lane times compare?

## Dashboard pages

### Page 1 - F1 over the years

- **KPI overview:** total drivers, races and season-level context at a glance
- **Driver performance:** points, wins and career comparisons with a dynamic driver profile
- **Season trends:** points and race outcomes over time
- **Constructor and circuit views:** team results and track-level breakdowns
- **DNF / status analysis:** retirement reasons and race completion patterns
- **Slicers:** season, driver, nationality, constructor, race and circuit

### Page 2 - What wins races?

![What wins races dashboard](assets/dashboard-page2.png)

Grid win rate, pole-to-win by circuit (circuits with at least 10 pole races), retirement rate by decade, teammate head-to-head and median pit-lane time.

Reading notes:
- The teammate table needs context: select one team and season, otherwise it shows career totals.
- Pit-lane medians are across mixed seasons and circuits, so teams are not directly comparable.

## Repository structure

```text
.
|-- assets/                                # Dashboard screenshots
|-- dataset/                               # Source data (Excel and CSV, 15 files)
|-- F1-Analysis-1950-2024.pbip             # Power BI project (open this)
|-- F1-Analysis-1950-2024.Report/          # Report definition (pages, visuals)
|-- F1-Analysis-1950-2024.SemanticModel/   # Semantic model (TMDL: tables, relationships, measures)
`-- README.md
```

## Open the report

- **View online:** use the live report link above.
- **Open locally:**
  1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
  2. Open `F1-Analysis-1950-2024.pbip`.
  3. Set the data folder once: **Home > Transform data > Manage parameters > DataFolder**. Enter the full path to this repo's `dataset/` folder, ending with a backslash (e.g. `C:\path\to\F1-analysis-1950-to-2024\dataset\`), then **Close & Apply** and **Refresh**.

## Data

Source tables are in `dataset/` (races, results, drivers, constructors, standings, lap times, pit stops, qualifying, circuits, seasons, status, sprint results, plus `driver_images_powerbi.csv`). All queries read through the `DataFolder` parameter.
