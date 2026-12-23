---
name: build-visualizations
description: Use when building or reviewing Canvas charts, simulations or interactive apps.
---

# Build visualizations

Canvas blocks are interactive React visuals bound to live model datasets (`[[build-model]]` owns native tables). They can hold anything you can draw and program with HTML, SVG and React.

Make an explorable explanation in the spirit of Bret Victor. The reader should come away understanding how the business behaves and what would tip it, including something they would not have thought to ask. The form, size, drawing, words and interaction are yours to decide.

Study the numbers first. Think of several ideas that differ in what they draw and how the reader explores, then build the one that reveals the most. Draw whatever decides the outcome, and let the reader take hold of it in the drawing and change it.

Render it, use it and look at it on desktop and phone. Fix what is broken, then improve the weakest part.

When someone asks for a particular chart or a change to an existing view, make that.

## Data

`inspect_canvas_library` with no target returns the full runtime reference.

- Declare a dataset for each table or layout the block reads. `{name, table}` reuses a saved table’s layout and stays live. Use one dataset per scenario or period to compare them.
- For a time series, put variables in `layout.rows` and `Date` in `layout.columns`. For a list of records, put fields in `layout.rows` (`useAs: "VARIABLE"` for mapped dimensions) and the record-ID dimension in `layout.columns` with `NO_GRANULARITY`.
- Restrict sensitive rows with the dataset’s `include`. A filter in code only hides them.
- When a view saves to the financial model or needs regression tests, read `[[save-canvas-inputs]]`.

## Render and update

- `validate: true` or `validate_code_blocks` renders the block and returns the values read, what was plotted and layout warnings from 360 to 1400 px.
- `visual_review.steps` operates anything with a `data-guide-anchor` ID, including a draggable handle. `visual_review.view`, `visual_review.viewport` and `visual_review.theme` choose the screen and theme. `phone-opening` or `viewport.touch: true` uses touch.
- Read a saved block with `inspect_canvas_blocks` before editing it. Use `source_patches` and `datasets` for small changes and full `source` for a redesign. Pass its `revision` as `if_revision` when a change depends on that version.
