# Power BI review — `f1 dashboard.pbix`

**What I inspected:** the `.pbix` package directly (report definition + data model), not just a screenshot. 1 page, 22 visuals, 16 model tables, 26,759 race results, 1,125 races (1950–2024), 861 drivers.

## The honest verdict

This is a **strong visual artefact and a weak analyst artefact**. It proves you can build a polished Power BI page, wire slicers, use custom DAX (the dynamic driver banner/photo with `LOOKUPVALUE` + `SELECTEDVALUE` + `TOPN` is genuinely advanced). It does **not yet** prove that you can define a metric, validate it, and turn it into a decision — which is what data analyst interviews probe.

Two of the charts are currently **wrong**, and a hiring manager who knows F1 will spot it.

---

## Bugs to fix first (these are the credibility killers)

### 1. "Reasons for DNF" is not showing DNFs
The chart uses `status.status` across **all** results. The largest bar is `Finished` (7,674 rows), followed by `+1 Lap` (4,037) and `+2 Laps` (1,613) — lapped drivers who were **classified**, not retirements.

**Fix:** filter to actual retirements, e.g. exclude `Finished`, `+1 Lap` … `+6 Laps`, `Did not qualify`, `Did not prequalify`, `Withdrew`, `Disqualified` (decide and document the definition), then show the top 10 reasons. Denominator should be DNFs, not all starts. Title it "Retirement reasons (% of DNFs)".

### 2. The two gauges are stacked on top of each other
- `Races Finished %` at x≈1009, y≈480, 272×239
- `Accident (%)` at x≈1025, y≈479, 256×239

They occupy almost the same rectangle, so one is hidden. **Fix:** give each its own column, or drop one and use a small-multiple / KPI card row instead.

### 3. "Races Finished %" mislabels its metric
`Completion %` = `SUM(Is Finished) / COUNT(resultId)`. Across the full 1950–2024 dataset that is **28.7%**, because:
- `Is Finished` excludes lapped-but-classified drivers (`+1 Lap` etc.), and
- the dataset includes the 1950s–70s, when retirement rates were far higher.

A viewer sees ~29% and concludes the model is broken. **Fix (pick one, state it in a note):**
- "Classified %" = Finished + lapped classifications, or
- scope the page to a modern era (e.g. 2010+) and rename to "Finish rate (2010+)".

### 4. Two KPI cards have no titles
The cards at the top-left show `CountNonNull(driverId)` and `CountNonNull(races.round)` with no label. A viewer cannot tell whether "861" is drivers or races. **Fix:** add text labels "Drivers" and "Races" (or `Drivers = DISTINCTCOUNT(...)`).

### 5. Metric definitions are inconsistent
`Total Points` = sprint points + race points, but `Race Wins` counts only `positionOrder = 1` in `results` — sprint wins are silently excluded. **Fix:** either drop sprint results from the page (simplest) and say "race points only", or add `Sprint Wins` / `Sprint Points` and label the totals.

### 6. Model hygiene
- The table named `res` is actually **circuits** (77 rows: circuitId, name, country…). It reads like `results` and makes the report hard to audit. Rename it `circuits`.
- `drivers - Copy` duplicates `drivers` purely to attach photos. Rename/merge; the `driver_images_powerbi` 1:1 bridge is fine, the copy is not.
- No proper Date table. `seasons.year` is fine for a year slicer, but add a Date dimension if you want YoY / rolling form.
- Inactive 1:1 `sprint_results.resultId → results.resultId` is acceptable, but document why it exists.

### 7. "Top Drivers" shows all 861 drivers
It is sorted by points but not limited. **Fix:** Top N = 10 via a visual-level filter, and add a rank column or `RANKX`.

---

## Design fixes (30 minutes, big payoff)

1. **Add a title and a one-line insight.** "F1 Performance Intelligence, 1950–2024 — reliability, not raw pace, separates champions" beats an untitled canvas.
2. **Six unlabelled slicers across the top** (race, driver, nationality, constructor, circuit, country) is a filter wall. Keep Season / Driver / Constructor; move race and circuit to a dedicated "Race Explorer" page or a drill-through.
3. **Group the page into three zones:** Who is performing (driver KPIs + points trend), Why (reliability / DNFs), and Context (constructor + circuit). Right now everything competes equally.
4. **Add at least one comparison.** Points by season is a line, but there's no benchmark (teammate, field average, previous season). Analysts are judged on comparisons, not single series.
5. **Add a "Data & definitions" footer** — source, seasons covered, definition of DNF and completion. This is exactly what separates a portfolio dashboard from a fan dashboard.
6. **Accessibility:** check contrast of `#686FA3` on white (it is borderline at small sizes), add alt text to the images/visuals, and test the mobile layout.

---

## How to talk about it in an interview

Don't say "I made an F1 dashboard". Say:

> "I built a Power BI performance model over 75 seasons of F1 results — 26k race entries and 1.1k races. The interesting part was metric definition: raw points mix sprint and race formats, and 'finished' undercounts lapped-but-classified drivers, so I separated classification rate from retirement reasons. The dashboard is used to compare driver form and reliability across eras."

Then be ready for: *"Why 1950–2024? How do you compare eras with different points systems? What would you change if this were a product team?"*

---

## Suggested fixes checklist

- [ ] Filter `Finished` / lapped statuses out of "Reasons for DNF" and retitle
- [ ] Un-stack the two gauges
- [ ] Fix or rescope "Completion %"
- [ ] Label the two top-left KPI cards
- [ ] Make points and wins use the same sprint treatment
- [ ] Rename `res` → `circuits`; drop `drivers - Copy`
- [ ] Top N = 10 on the drivers table
- [ ] Add title + insight line + definitions footer
- [ ] Reduce slicers to 3 primary filters
- [ ] Add one benchmark comparison
