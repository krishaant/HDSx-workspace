# Reproducibility Note

- The dashboard is `assignments/assignment07-dashboard/submission/dashboard.qmd`, copied from `dashboard-starter.qmd`, which I left unchanged. 
- It reads the committed classroom CSV through a relative path (`examples/nhanes-equity/data/nhanes_equity_v6.csv`) and needs only `tidyverse` and `knitr`, with no credentials or local-only files. 
- I rendered it from the repository root with `quarto render assignments/assignment07-dashboard/submission/dashboard.qmd` locally in VS Code on macOS (Quarto 1.7.31, R 4.4.3), once per control value listed in `testing-log.md`, producing `dashboard.html`.

