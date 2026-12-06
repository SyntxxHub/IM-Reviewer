# Information Management Reviewer

A Google Forms-inspired study website with written exercises and an interactive EERD diagram board.

## Features
- Clean Google Forms-style layout with white question cards and purple accents
- Study guide for EERD to Relational Model, Normalization (1NF, 2NF, 3NF), and SQL syntax
- Written practice activities with answer-reveal controls
- Interactive Miro-like EERD builder:
  - Add and delete table/entity boxes
  - Edit table names and attributes
  - Drag boxes around the board
  - Connect two boxes with arrow connectors and relationship labels
  - Click a connector to remove it
  - Restore the sample diagram

## Run locally
Open `index.html` in a browser. No installation or server is required.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Open the GitHub Pages URL shown in the Pages settings.

The EERD board is a lightweight in-browser practice tool. It does not save diagrams to a database; refresh the page to return to the sample diagram.
