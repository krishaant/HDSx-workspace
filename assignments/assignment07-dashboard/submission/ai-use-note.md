# AI Use Note

## Tool

- I used Claude. 

## What AI helped with
- **Supporting notes:** I wrote first drafts of `dashboard-adaptation-note.md`, `before-after-text.md`, `limitation-note.md`, `privacy-check.md`, `testing-log.md`, and `reproducibility-note.md`. Then I told Claude to see if to polish markdown format and check if anything was missing.
- **Audience and dashboard question:** I proposed the nonprofit program-analyst audience and the low-income vs middle-income question. I went through it with Claude and kept it because it fits a non-technical audience.
- **Expected values for testing:** I computed cycle-level counts and mean BMI for the Low and Middle Income groups. I asked Claude how I can check though. 

## What AI did not do

- Did not render the dashboard, run my tests, or take the screenshot. I rendered `dashboard.qmd` myself and created `dashboard-preview.png`.
- Did not change any analysis code. The filter, grouping, and summary logic are identical to `dashboard-starter.qmd`.


## Data handling

- No row-level data was pasted into the chat.
- Only aggregate results (counts and means per cycle) which I pasted were shown in the chat.

## How I checked it

1. **Table values:** rendered with `selected_income <- "Low Income (<1.3)"` and `"Middle Income"` and confirmed the 1999-2000 rows matched Claude's expected values (n = 1091, mean 28.8; n = 1327, mean 29.0).
2. **Missing cycle claim:** confirmed the rendered table and x-axis go directly from 2017-2018 to 2021-2023, so there is no 2019-2020 cycle in this dataset.
3. **No overclaiming:** confirmed the caption and limitation note describe unweighted sample averages only and make no causal or national-prevalence claim.
4. **No logic changes:** compared `submission/dashboard.qmd` against `dashboard-starter.qmd`; only the audience, question, and caption text differ.
5. **Units:** confirmed BMI is in kg/m², as stated in the new caption.

## What I changed from the AI drafts

- I just read through, made edits and pushed back on something I though was wrong.

## Responsibility

I reviewed every AI-drafted sentence before submitting, and I am responsible for the final content.



