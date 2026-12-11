# U.S. Commercial Flight Cancellations — Star-Schema Power BI Analysis

## Overview
* 2–3 sentences stating the dataset size (**5.82M** commercial flights, **1.54%** overall cancellation rate), the star-schema design (`flights` fact table connected to `airlines`, cancellation reasons, and origin/destination airports), and the operational goal: separating external disruptions from controllable airline and aircraft-level issues[cite: 4, 7, 8, 11].
* Add a quick note on file format: raw 100+ MB files/data are omitted; the repo includes the lightweight Power BI template (`.pbit`) and exported report PDF[cite: 4].

## Key Findings
* **Controllable vs. External Cancellations:** Summarize the split—**28.13%** controllable (**28.11%** carrier, **0.02%** security) versus weather (**54.35%**, ~49K) and National Air System (**17.52%**, ~16K), plus winter seasonality[cite: 4, 7, 8, 11].
* **Carrier Share vs. Overall Reliability (Base-Rate Trap):** Contrast cancellation share against true flight rate—e.g., **Hawaiian Airlines** (~0.22% carrier cancellation rate despite 99.42% carrier share of cancellations) vs. **American Eagle** (**5.10%** overall cancellation rate) and **Delta** (**0.39%** overall)[cite: 8, 11].
* **Aircraft Tail-Number Outliers:** Note the `>10 flights` filter per tail number to avoid small-sample noise, and highlight the highest-rate maintenance/carrier outlier airframes (up to **~14%**) versus low-rate aircraft (**0.03%–0.05%**)[cite: 7, 8, 11].

## Data Model & DAX Logic
* **Schema & Relationships:** Brief bullet list of the fact table and dimension tables (including separate/role-playing origin and destination airport relationships)[cite: 4].
* **Key Measures & Guardrails:** List your core DAX ratios (`Cancellation Rate`, `Carrier Share of Cancellations`, `Controllable Cancellation Share` / `Left To Work With`, and distinct-aircraft / `>10 flights` tail-number filters) and why `DIVIDE` / `CALCULATE` are used[cite: 4, 7].

## Dashboard Previews
* Embed 2–3 screenshots from your cleaned report (e.g., `assets/executive_overview.png` and `assets/airline_reliability.png`) once exported[cite: 4, 8, 11].

## Repository Contents
* `us_flight_cancellations.pbit` — Power BI template with data model, Power Query steps, and DAX measures[cite: 4].
* `US_Flight_Cancellations_Report.pdf` — Exported multi-page report preview[cite: 4].
* `assets/` — Dashboard screenshots referenced above[cite: 4].
