# Formula 1 Analysis (1950-2024)

![F1 Performance Dashboard](assets/dashboard.png)

Power BI dashboard exploring 75 seasons of Formula 1 (1950-2024) across drivers, constructors, circuits, and race outcomes. Built on a 15-table data model covering 1,125 races and 26,759 race entries.

**Live report (Power BI):** https://app.powerbi.com/links/htK6WPnxWH?ctid=7b887c76-d8d8-4448-9bf5-a51820345eb4&pbi_source=linkShare  
*(Requires Power BI sign-in; for public no-sign-in access, use Power BI Service "Publish to web".)*

## Questions this dashboard answers

- Has car reliability improved over the decades?
- Which drivers and constructors dominated their eras?
- How much do scoring-system changes distort "points" comparisons across eras?
- Which teams convert front-row starts into wins most consistently?
- How much does starting position (especially pole) matter for winning?
- How do teammate qualifying battles and pit-lane times compare?

## Key findings

1. **Reliability improved sharply over time.** Early F1 seasons (1950s-1970s) show a much higher share of retirements due to mechanical failures and accidents, while modern seasons have far fewer DNFs. The sport's biggest performance shift is not just speed - it's the ability to finish races.
2. **Era dominance is concentrated.** Championship success clusters around a few driver-constructor pairings in each era (for example, Schumacher/Ferrari, Vettel/Red Bull, Hamilton/Mercedes, Verstappen/Red Bull), rather than being evenly spread across the grid.
3. **Raw points are not comparable across eras.** The points system changed multiple times (notably 1991, 2003, 2010, and the addition of fastest-lap/sprint points), so season point totals jump for rule reasons as much as performance reasons. Wins or share-of-points are safer comparisons than raw points.
4. **DNFs are mostly mechanical, not "did not start".** When filtering to actual race retirements (excluding non-starts such as DNQ - "Did not qualify" alone accounts for 1,025 entries that never started), the leading retirement causes are mechanical and contact-related: Engine (2,026), Accident (1,062), Collision (854), Gearbox (810), and Spun off (795). Finishing has historically been a core competitive advantage.

> Note on the points trend: the sharp rise in driver points in the 2000s and especially after 2010 reflects scoring-rule changes, not just better performance. Use wins/share-of-points views for cross-era comparisons.

## Page 2 - What wins races?

![What wins races dashboard](assets/dashboard-page2.png)

This page focuses on starting position, circuit context, reliability by era, teammate head-to-head, and pit-lane time.

### Findings (Page 2)

- **Pole position is a major advantage, but not a guarantee.** Overall, the pole sitter won **42.8%** of races (481 of 1,125). In **2023**, the pole sitter won **63.6%** (14 of 22 races) - showing how strong the front-grid advantage can be in a dominant-car era.
- **Win probability drops quickly with grid position.** Grid P1 has the highest conversion rate; outside the front rows the chance of winning falls off steeply (grid 1-20 view).
- **Pole-to-win conversion depends on circuit.** Tracks with limited overtaking/track-position bias show higher pole-to-win rates than tracks where strategy and overtaking are easier (circuit view filtered to circuits with >= 10 pole races).
- **Reliability improved by decade.** Retirement rate (DNFs among starters, excluding "did not qualify/start/withdrew" and classified finishers) is highest in early decades and falls substantially in modern decades - consistent with Page 1's DNF story.
- **Teammate comparison is context-dependent.** The teammate table compares average qualifying position, qualifying head-to-head wins, and race points; it is meant to be read with one constructor and one season selected.
- **Pit-lane time is not the same as stationary pit-stop time.** The pit chart shows median pit-lane time (seasons with pit data only), which includes pit-lane travel and varies by circuit/team context.

## Dashboard highlights

- **KPI overview** - total drivers, races, and season-level context at a glance
- **Driver performance** - points, wins, and career comparisons with dynamic driver profile
- **Season trends** - points and race outcomes tracked over time
- **Constructor & circuit views** - team results and track-level breakdowns
- **DNF / status analysis** - retirement reasons and race completion patterns
- **What wins races (Page 2)** - grid win rate, pole-to-win by circuit, retirement rate by decade, teammate H2H, median pit-lane time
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
  3. If Power BI asks for the data source path, point it to the `dataset/` folder in this repo and refresh.

## Data & tools

- **Source data:** Excel tables in `dataset/` (races, results, drivers, constructors, standings, lap times, pit stops, qualifying, circuits, seasons, and status).
- **Tool:** Power BI Desktop (PBIP project format)
- **Model:** 15 data tables with relationships across race, driver, constructor, circuit, and status dimensions.
