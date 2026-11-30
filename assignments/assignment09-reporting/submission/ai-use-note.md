# AI Use Note

## Tool

Claude (Anthropic).

## What AI helped with

- **Report draft:** Claude drafted `report.qmd` from the course template, my A7 dashboard code (same cohort and filters), and my A8 briefing (same audience and question). It added the three-group figure, the change table, the missing-data table, the median sensitivity check, and inline R code for every number in the text.
- **Bibliography:** Claude added entries for NHANES Tutorials, R, the tidyverse, and Quarto to `references.bib`.
- **Notes:** Claude drafted `grounding-audit.md`, `publishing-checklist.md`, and `m3-update-note.md`.
- **Testing:** Claude test-rendered the report on a made-up dataset with the same column names (`Cycle`, `Age`, `IncomeGroup`, `BMI`) to confirm the code runs. That test used no real NHANES data.

## Data handling

No row-level data were shared with AI. The classroom CSV stayed on my computer. In the chat I shared only the column names, my A7 aggregate values (cycle-level counts and means), and my rendered `report.html`, which contains only group-level tables and the figure.

## How I checked it

- I rendered `report.qmd` on my laptop with the real classroom data and opened `report.html`.
- I shared the rendered report with Claude and we checked the Low and Middle income rows in Table 1 against my A7 testing log and A8 deck. They match (28.8 to 30.4, n = 1,091 and 1,141; 29.0 to 30.3, n = 1,327 and 1,965).
- We checked each claim in the summary against Tables 1 to 3 and Figure 1 (recorded in `grounding-audit.md`).
- We searched the submission files and the rendered HTML for local paths such as `/Users/` and found none.

## Responsibility

I reviewed the final report and notes, and I am responsible for their content.
