# Information Management Interactive Practice Reviewer

A browser-based practice website for the Information Management topics:
- EERD to Relational Model
- Normalization (1NF, 2NF, 3NF)
- Written SQL syntax

## Source alignment
- `Turning Business Rule to ERD (1).pdf` teaches business-rule analysis, entity identification, relationship cardinality, and drawing an ERD. It is related preparation, but it is not the relational mapping exercise itself.
- Chapter 5 PPT: entity and attribute types, strong/weak entities, relationship degrees, and cardinality.
- Chapter 6 PPT: transforming EER diagrams into relations (regular entities, composite and multivalued attributes, weak entities, binary relationships, associative entities, unary relationships, ternary relationships) and normalization.
- `NORMALIZATION ACTIVITY.pdf`: original OrderID / CustomerID / CustomerName / ProductID / ProductName / SupplierName / OrderDate / Quantity / TotalPrice table.

## Features
- EERD mapping exercises with draggable table boxes.
- Edit table and attribute names; mark fields as PK, FK, or PK/FK.
- Connect tables with labeled arrows; drag boxes to arrange the diagram.
- Automatic checking of required tables, attributes, and key markings.
- Normalization builder: drag attributes into relation boxes and mark keys.
- Guided normalization practice with explicit functional dependencies.
- Uploaded normalization activity included as a separate mode. The handout does not state the primary key or functional dependencies, so the site intentionally does not claim one official auto-graded decomposition for that worksheet.
- Written SQL practice for CREATE TABLE, FOREIGN KEY, UPDATE, DELETE, SELECT/WHERE, LIKE, CREATE VIEW, and ALTER TABLE.

## Run locally
Open `index.html` in a modern browser. No dependencies or installation are needed.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Choose **Deploy from a branch**.
5. Select `main` and `/(root)`, then save.
6. Open the published Pages URL.

The practice work is client-side and is not saved to an account or server. Refreshing the page resets the current work.
