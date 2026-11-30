# Testing Log

- **Command (run from the repository root):** `quarto render assignments/assignment07-dashboard/submission/dashboard.qmd`
- **Date tested:** November 17, 2026 (Quarto 1.7.31, R 4.4.3, macOS)
- **Run 1, `selected_income <- "Low Income (<1.3)"`:** Rendered without errors. The first table row was 1999-2000, n = 1091, mean_bmi = 28.8, and the last row was 2021-2023, n = 1141, mean_bmi = 30.4.
- **Run 2, `selected_income <- "Middle Income"`:** Rendered without errors. The table, title, and line all updated. The first row was 1999-2000, n = 1327, mean_bmi = 29.0, and the last row was 2021-2023, n = 1965, mean_bmi = 30.3. The caption stayed the same and still listed the exclusions. Warnings: none.