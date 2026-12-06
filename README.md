# Information Management Interactive Practice Reviewer

A single-page website for GitHub Pages. No installation or backend is required.

## Included sections
- EERD to Relational Model: six exercises. Source EERD entities/attributes are shown separately from the blank answer workspace.
- Normalization: draggable attribute chips (also tap-to-place for touch screens), relation boxes, PK/FK labels, completeness checking, and sample layouts.
- SQL Written Practice: eight written-answer prompts with revealable sample SQL statements.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Extract the ZIP.
2. Upload `index.html` and `README.md` to the root of your GitHub repository.
3. Open Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/(root)`, then Save.

## Important notes
- The class normalization PDF shows its own 1NF, 2NF, and 3NF layouts, but does not explicitly list functional dependencies. The website reproduces the worksheet's layouts and avoids claiming an unsupported official dependency set.
- The guided normalization exercise has explicitly stated practice dependencies so it can be used for dependency-based practice.
- The EERD checker gives structural feedback, not a complete automated grading of every valid schema.
- Answers are stored only in the current page session; refreshing resets the work.
