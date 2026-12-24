---
name: import-model
description: Use when rebuilding a spreadsheet, export or document as a native cfo.ai model.
---

# Import model

Rebuild external spreadsheets, exports, or documents into named cfo.ai variables, dimensions, scenarios, formulas, and tables (`[[build-model]]`, `[[build-visualizations]]`, `[[connect-data-sources]]`).

- Cover every business-relevant visible section, period, scenario, statement, and view unless narrowed.
- Never modify source files.
- Rebuild tabs exporting connected systems over the live connection (`[[connect-data-sources]]`).
- Keep export-vs-live comparisons in chat unless requested on a page.
- Answer workbook questions from the file before rebuilding, noting whether a rebuild started or finished.
- Update prior import/export variables instead of duplicating (`## Updating from a newer version`).
- Read rebuilt variables in comparison tables, not typed copies.
- Treat subtotal-only exports (bank exports, aging, timesheets) as source data (`[[connect-data-sources]]`), not models.

## Sheet scope

- Cover visible sheets and hidden cells they read.
- Name other hidden sheets as hidden in the source map.
- Include hidden sheets named in the request.

## Survey, source map, and mapping

- State your method before reading, report structure and scope after surveying, and claim parity only for reconciled sections.
- Record sheet, range, purpose, periods, attachment ID (`runway-file-...`), and destination (page/variables, CSV, or connection/query) in dependency order.
- Give each in-scope tab a same-named page and each labeled section a table, except raw transaction and repeated per-item tabs.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Source | cfo.ai mapping |
| --- | --- |
| Raw rows (`>200` fixed values) | Clean CSV at true grain (distinct quantities in separate columns, business date column, not `Date`), load via `edit_integrations` (`ingest_csv`), map via saved query (`[[connect-data-sources]]`), and label existing dimension items via `edit_dimension_mappings` (`map`) keyed on an imported column |
| Editable inputs | Typed cells keeping inputs, dated changes, zeros |
| Repeated row groups, tabs, column bands | One variable by shared dimension on one page |
| Account/category lookups | Dimension mappings (`[[map-imported-records]]`), not formula filters |
| Repeated exact lookups by position, excluding account/category mappings | Number positions in source order on a shared dimension. For each range, key and search direction, reuse a variable with the first (`min`) or last (`max`) matching position to read the full return row or column. Check duplicates, missing keys, multi-cell results and overrides against the workbook. |
| Case selectors, case tabs, `FY26 Budget` columns | Scenarios sharing variables and `Date`, never an additive dimension (inspect existing scenarios first) |
| Subtotals and totals | Native formulas as tie-out targets, never raw inputs (keep parent rows with direct postings) |

- Reconcile to source close (disclose any `Last close` move). Never stretch `Actuals` into forecast, keep post-close data separate, and never spread annuals without a rule.
- Preserve operands, constants, windows, and methods. Build and disclose editable logic for value-only sources.
- Aggregate one-variable ranges over items and a relative/fixed window (e.g. `SUM(C7:N8)` at current month `K11` for cost lines `A`/`B`):

```formula
sum(`Cost`$[`Cost line` in {"A", "B"}, Date.Month in [-8]:[3]])
```

## Build and tie out sheet by sheet

1. Save the source map and import record on a `Main` summary page naming `runway-file-...`, and show the map in chat before building.
2. Build one sheet at a time in source-map order so shared schema locks do not time out.
3. Check later rows/columns, subtotals, boundaries, actuals, forecasts, and scenarios. Report source and corrected values if neighboring formulas expose a bug.
4. Create a timeless `Workbook tie-out` table (exact name) on `Main` with the four file-named objects below (first import included), and never write another import's objects.
   - In one final write per sheet, append each table's total/last row at first and last period, or once if timeless (step 3 adds no rows).
   - If asked to check every cell, load file values as raw rows read only by the check.
5. Finish a sheet only after retyping its workbook values from the current file. Without current-file tie-out rows, it is unfinished even if tables exist. Skip excluded or check-free sheets.
6. Report built scope, assumptions, corrected bugs, unmapped items, and per-sheet tie-out (checked cells, differences, causes).

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Object | Example | Definition |
| --- | --- | --- |
| Cell dimension | `Workbook cell (Wholesale plan)` | Sheet-and-address item per checked cell (`P&L!N24`) |
| Workbook value | `Workbook value (Wholesale plan)` | Typed, retyped on update |
| cfo.ai value | `cfo.ai value (Wholesale plan)` | Formula reading rebuilt variable |
| Difference | `Tie-out difference (Wholesale plan)` | cfo.ai value minus workbook value, saved once as the default for all rows |

### Resume or run in background

- To resume in any chat, read the source map and `Workbook tie-out`, skip finished sheets, and continue the first unfinished sheet from existing tables (`edit_tasks` `retry` if stopped).
- For `edit_tasks` background builds, survey and map in chat first, put the map, tie-out spec, and finished-sheet rule in `brief`. Chain the steps in this order.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Stage | Scope |
| --- | --- |
| 1. Foundation | `Date`, `Last close`, dimensions, mappings, scenarios, `Main`, source map |
| 2. Sheets | One step per sheet chained via `depends_on` (combine neighbors if over cap, noted temporary inputs for forward refs) |
| 3. Cross-sheet | Replace temporary inputs with live formulas, verify cross-sheet, statement, cash, and scenario tie-outs, report per-sheet results |

## Updating from a newer version

1. Diff each section against the prior source-map attachment. Apply added/removed sections and changed tables, formulas, or CSVs while keeping unchanged-section edits and explicit user rules even in changed sections.
2. Update changed source-map entries and the attachment ID, keeping unchanged entries and user rules.
3. Update `Main`'s existing `Workbook tie-out` table without adding check tables or check prose to pages:
   - If it shares its cell dimension or variables with another import, move only this file's rows into new file-named objects, repoint this table, and remove them from the shared set.
   - Identify this file's rows by whether their cfo.ai value formula reads a variable on its source-map pages (sheet names like `P&L` repeat across files).
   - Write only objects this table reads, keeping its existing names (plain on older imports) and using `Name#hex` refs (`Workbook value#a3f`) on collisions.
   - Replace this file's entire earlier row set per rebuilt sheet, including accumulated history, and keep rows for unchanged sheets still in source.
4. Report checked cells per sheet (workbook value, cfo.ai value, preserved choice vs. unexplained).
5. Resume interrupted updates by re-comparing and skipping matching sections.
