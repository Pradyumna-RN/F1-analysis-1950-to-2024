# Formula 1 Analysis (1950–2024)

![F1 dashboard](assets/dashboard.png)

Power BI dashboard exploring Formula 1 history across seasons, drivers, constructors, and circuits.

## What the dashboard covers

- **Season trends** — points and race outcomes over time
- **Driver performance** — wins, podiums, points, and career comparisons
- **Constructor performance** — team results and standings
- **Circuit view** — race locations and track-level results
- **Interactive filters** — slice by season, driver, constructor, and circuit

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
├── docs/
│   └── data-model-notes.md        # Model/metric review notes
├── F1-Analysis-1950-2024.pbix     # Power BI report
└── README.md
```

## Open the report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `F1-Analysis-1950-2024.pbix`.
3. If Power BI asks for the data source path, point it to the `dataset/` folder in this repo and refresh.

## Data

The `dataset/` folder contains the Excel source tables used by the report (races, results, drivers, constructors, standings, lap times, pit stops, qualifying, circuits, seasons, and status).

## Notes

- Model/measure review notes are in [`docs/data-model-notes.md`](docs/data-model-notes.md).
- The `.pbix` is the main dashboard artifact; the screenshot above is a quick preview for GitHub.
