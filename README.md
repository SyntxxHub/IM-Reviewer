# Information Management Interactive Practice Reviewer

A single-page website for GitHub Pages.

## Included sections
- EERD to Relational Model: six exercises with separate source entity cards and blank answer tables. The checker compares table names, attributes, and key labels against each exercise's expected mapping.
- Normalization: choose the exercise and 1NF, 2NF, or 3NF stage. Drag or tap attribute chips into relation boxes, mark key roles, and check the relation names, attribute placement, and key labels.
- SQL Written Practice: eight written-answer prompts in a VS Code-style SQL editor with line numbers, SQL syntax highlighting, indentation, and answer checking. The editor uses CodeMirror from a public CDN; if the CDN is unavailable, the answer area remains a usable plain-text fallback.

## Run locally
Open `index.html` in a modern browser with internet access for the enhanced SQL editor.

## Publish with GitHub Pages
1. Extract the ZIP.
2. Upload `index.html` and `README.md` to the root of your GitHub repository.
3. Open Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/(root)`, then Save.

## Important notes
- The class normalization PDF provides sample 1NF, 2NF, and 3NF layouts but does not explicitly list a complete set of functional dependencies. The worksheet checker matches the layouts shown in the PDF rather than inventing dependencies.
- The guided normalization exercise uses explicitly stated practice dependencies.
- The worksheet's printed 3NF layout omits product-related attributes shown in its earlier 2NF layout; the website reflects the printed 3NF layout and does not silently fill in missing tables.
- EERD/normalization checkers compare against the included exercise solution. If an instructor accepts an alternate but equivalent schema, compare the result with the class rules as well.
- Answers are stored only in the current page session; refreshing resets the work.
