# Formula 1 Analysis (1950–2024)

![F1 Performance Dashboard](assets/dashboard.png)

Power BI dashboard exploring 75 seasons of Formula 1 (1950–2024) across drivers, constructors, circuits, and race outcomes. Built on a 16-table model covering 1,125 races and 26,759 race entries.

## Questions this dashboard answers

- Has car reliability improved over the decades?
- Which drivers and constructors dominated their eras?
- How much do scoring-system changes distort “points” comparisons across eras?
- Which teams convert front-row starts into wins most consistently?

## Key findings

1. **Reliability improved sharply over time.** Early F1 seasons (1950s–1970s) show a much higher share of retirements due to mechanical failures and accidents, while modern seasons have far fewer DNFs. The sport’s biggest performance shift is not just speed — it’s the ability to finish races.
2. **Era dominance is concentrated.** Championship success clusters around a few driver–constructor pairings in each era (for example, Schumacher/Ferrari, Vettel/Red Bull, Hamilton/Mercedes, Verstappen/Red Bull), rather than being evenly spread across the grid.
3. **Raw points are not comparable across eras.** The points system changed multiple times (notably 1991, 2003, 2010, and the addition of fastest-lap/sprint points), so season point totals jump for rule reasons as much as performance reasons. Wins or share-of-points are safer comparisons than raw points.
4. **DNFs are mostly mechanical, not “did not start”.** When filtering to actual race retirements (excluding non-starts such as DNQ — “Did not qualify” alone accounts for 1,025 entries that never started), the leading retirement causes are mechanical and contact-related: Engine (2,026), Accident (1,062), Collision (854), Gearbox (810), and Spun off (795). Finishing has historically been a core competitive advantage.

> Note on the points trend: the sharp rise in driver points in the 2000s and especially after 2010 reflects scoring-rule changes, not just better performance. Use wins/share-of-points views for cross-era comparisons.

## Dashboard highlights

- **KPI overview** — total drivers, races, and season-level context at a glance
- **Driver performance** — points, wins, and career comparisons with dynamic driver profile
- **Season trends** — points and race outcomes tracked over time
- **Constructor & circuit views** — team results and track-level breakdowns
- **DNF / status analysis** — retirement reasons and race completion patterns
- **Interactive slicers** — filter by season, driver, nationality, constructor, race, and circuit

## Repository structure

```text
.
├── assets/
│   └── dashboard.png              # Dashboard preview
├── dataset/                       # Source data (Excel)
│   ├── circuits.xlsx
│   ├── constructor_results.xlsx
│   ├── constructor_standings.xlsx
│   ├── constructors.xlsx
│   ├── driver_standings.xlsx
│   ├── drivers.xlsx
│   ├── lap_times.xlsx
│   ├── pit_stops.xlsx
│   ├── qualifying.xlsx
│   ├── races.xlsx
│   ├── results.xlsx
│   ├── seasons.xlsx
│   ├── sprint_results.xlsx
│   └── status.xlsx
├── F1-Analysis-1950-2024.pbix     # Power BI report
└── README.md
```

## Open the report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `F1-Analysis-1950-2024.pbix`.
3. If Power BI asks for the data source path, point it to the `dataset/` folder in this repo and refresh.

## Data & tools

- **Source data:** Excel tables in `dataset/` (races, results, drivers, constructors, standings, lap times, pit stops, qualifying, circuits, seasons, and status).
- **Tool:** Power BI Desktop (`.pbix`)
- **Model:** 16 tables with relationships across race, driver, constructor, circuit, and status dimensions.
