# Dashboard Adaptation Note

## Audience

A program analyst at a community health nonprofit preparing a five-minute internal briefing for staff who plan nutrition programs for lower-income adults. The staff are not trained in statistics.

## Dashboard Question

Among adults age 20-80 in the classroom NHANES dataset, is mean BMI in the low-income group (PIR below 1.3) higher in the most recent cycle (2021-2023) than in the first cycle (1999-2000), and does the middle-income group show a similar pattern?

## Control And Visualization

- Control or interaction: the `selected_income` value in the `dashboard-control` chunk (a static stand-in for a dropdown). Valid values are `"Low Income (<1.3)"`, `"Middle Income"`, and `"High Income (>3.5)"`.
- Visualization affected: the line chart of mean BMI by NHANES cycle (`dashboard-plot`), plus the summary table above it (`dashboard-summary`).
- What changes when the control changes: the rows used in the summary, so the table's `n` and `mean_bmi` values, the plotted line, and the plot title all update to the selected income group. The cohort filter (age 20-80, non-missing BMI and cycle) and the summary method do not change.

## Before And After

| Original text | Revised text | Why the revision helps |
|---|---|---|
| Plot caption: "Descriptive, unweighted classroom summary. Missing BMI, income group, cycle, and out-of-cohort ages are excluded." | Plot caption: "Each point is the average BMI (kg/m²) of sampled adults in that cycle, not a national estimate. No 2019-2020 cycle appears in this dataset, so the last step on the x-axis covers a longer gap than the others. Unweighted. Excludes people with missing BMI, income group, or cycle, and ages outside 20-80." | A non-technical audience may not know what "unweighted" or "out-of-cohort" means. The new caption says what a point represents, gives BMI units, warns that the x-axis spacing hides a missing cycle (the jump from 2017-2018 to 2021-2023 looks like any other step), and keeps the original exclusions and the unweighted caveat. |

I also replaced the starter's audience and question text in the "Audience Question" section so the page matches the audience above. No code that filters, groups, or summarises data was changed.

## KT Rationale

The audience will likely glance at the line and read it as "BMI went up over time for poor adults in the US." The caption change targets the two easiest misreadings: treating sample averages as national estimates, and reading the last step as the same time interval as the rest.

## Test Result

See `testing-log.md`.

## Limitation

See `limitation-note.md`.

## Privacy Check

See `privacy-check.md`.
