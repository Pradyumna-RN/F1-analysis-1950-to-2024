# Formula 1 Analysis (1950-2024)

![F1 Performance Dashboard](assets/dashboard.png)

Power BI dashboard exploring 75 seasons of Formula 1 (1950-2024) across drivers, constructors, circuits, and race outcomes. Built on a 15-table data model covering 1,125 races and 26,759 race entries.

**[View the live Power BI report](https://app.powerbi.com/links/htK6WPnxWH?ctid=7b887c76-d8d8-4448-9bf5-a51820345eb4&pbi_source=linkShare)**

## Questions this dashboard answers

- How have retirement rates changed over the decades?
- Which drivers and constructors dominated their eras?
- How much do scoring-system changes distort "points" comparisons across eras?
- How much does starting position (especially pole) matter for winning?
- How do teammate qualifying battles and pit-lane times compare?

## Key findings

1. **Retirements have fallen sharply since the 1980s.** Retirement rate (retired / starters) peaked at 54.6% in the 1980s (48.7% in the 1950s) and fell to 14.0% in the 2020s.
2. **Pole position is a big advantage.** The pole sitter won 42.8% of races (481 of 1,125); the win rate drops steeply for lower grid slots.
3. **Most retirements are mechanical.** Among starters who retired, Engine (2,026) leads, followed by Accident (1,062) and Collision (854).

> Note on the points trend: the sharp rise in driver points in the 2000s and especially after 2010 reflects scoring-rule changes, not just better performance. Use wins/share-of-points views for cross-era comparisons.

## Page 2 - What wins races?

![What wins races dashboard](assets/dashboard-page2.png)

This page focuses on starting position, circuit context, reliability by era, teammate head-to-head, and pit-lane time.

### Findings (Page 2)

- **Pole wins 42.8% overall** (481 of 1,125 races); 63.6% in 2023 (14 of 22 races).
- **Win rate falls with grid position** - highest at P1, steeply lower outside the front rows (grid 1-20).
- **Pole-to-win varies by circuit** (circuits with at least 10 pole races only).
- **Retirements fell sharply after the 1980s:** 54.6% in the 1980s to 14.0% in the 2020s (48.7% in the 1950s).
- **Teammate table needs context:** select one team and season - otherwise it shows career totals.
- **Pit-lane medians are close:** the chart shows median pit-lane time (s, to the nearest ms) by team across mixed seasons/circuits, so teams are not directly comparable.

## Dashboard highlights

- **KPI overview** - total drivers, races, and season-level context at a glance
- **Driver performance** - points, wins, and career comparisons with dynamic driver profile
- **Season trends** - points and race outcomes tracked over time
- **Constructor & circuit views** - team results and track-level breakdowns
- **DNF / status analysis** - retirement reasons and race completion patterns
- **What wins races (Page 2)** - grid win rate, pole-to-win by circuit, retirement rate by decade, teammate H2H, median pit-lane time chart
- **Interactive slicers** - filter by season, driver, nationality, constructor, race, and circuit

## Repository structure

```text
.
|-- assets/
|   |-- dashboard.png                      # Dashboard preview (Page 1)
|   `-- dashboard-page2.png                # Dashboard preview (Page 2)
|-- dataset/                               # Source data (Excel)
|   |-- circuits.xlsx
|   |-- constructor_results.xlsx
|   |-- constructor_standings.xlsx
|   |-- constructors.xlsx
|   |-- driver_standings.xlsx
|   |-- driver_images_powerbi.csv
|   |-- drivers.csv
|   |-- drivers.xlsx
|   |-- lap_times.xlsx
|   |-- pit_stops.xlsx
|   |-- qualifying.xlsx
|   |-- races.xlsx
|   |-- results.xlsx
|   |-- seasons.xlsx
|   |-- sprint_results.xlsx
|   `-- status.xlsx
|-- F1-Analysis-1950-2024.pbip             # Power BI project
|-- F1-Analysis-1950-2024.Report/          # Report definition
|-- F1-Analysis-1950-2024.SemanticModel/   # Semantic model (TMDL)
`-- README.md
```

## Open the report

- **View online:** [Power BI published report](https://app.powerbi.com/links/htK6WPnxWH?ctid=7b887c76-d8d8-4448-9bf5-a51820345eb4&pbi_source=linkShare)
- **Open locally:**
  1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
  2. Open `F1-Analysis-1950-2024.pbip` (Power BI Project).
  3. Set the data folder once: **Home → Transform data → Manage parameters → DataFolder** → enter the full path to this repo's `dataset/` folder (ending with a backslash, e.g. `C:\path\to\F1-analysis-1950-to-2024\dataset\`), then **Close & Apply** and **Refresh**.

## Data & tools

- **Source data:** Excel tables and CSVs in `dataset/` (races, results, drivers, constructors, standings, lap times, pit stops, qualifying, circuits, seasons, status, plus `drivers.csv` and `driver_images_powerbi.csv`). All queries read via the `DataFolder` parameter.
- **Tool:** Power BI Desktop (PBIP project format)
- **Model:** 15 data tables with relationships across race, driver, constructor, circuit, and status dimensions.
