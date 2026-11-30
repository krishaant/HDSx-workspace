# Source Note

- **Dataset:** `examples/nhanes-equity/data/nhanes_equity_v6.csv`, a cleaned classroom version of NHANES (cycles 1999-2000 to 2021-2023) prepared by the SPPH 381H course team, who added derived columns such as `IncomeGroup`.
- **Original source:** Centers for Disease Control and Prevention, National Center for Health Statistics. *National Health and Nutrition Examination Survey*, public-use survey data and documentation. <https://wwwn.cdc.gov/nchs/nhanes/> (cited in the deck as `[@cdc-nhanes]` from `references.bib`).
- **Traceability:** the figure and numbers come from the Assignment 7 dashboard code (`assignments/assignment07-dashboard/submission/dashboard.qmd`), rerun inside `slides.qmd` with `selected_income <- "Low Income (<1.3)"`; the middle-income values come from the same code with `selected_income <- "Middle Income"` (see the A7 `testing-log.md`). All figures are unweighted sample means.
