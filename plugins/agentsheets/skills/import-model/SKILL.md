---
name: import-model
description: Use when rebuilding a spreadsheet, export or document as a native cfo.ai model.
---

# Import model

Rebuild a spreadsheet, export or document as cfo.ai variables, dimensions, scenarios, formulas and tables. `[[build-model]]` covers modeling, `[[build-visualizations]]` covers visuals and `[[connect-data-sources]]` covers live data.

- Rebuild every section, period, scenario, statement and view that matters to the business, unless the user asks for less.
- Never change the source file.
- If the user asks a question about the workbook, answer it from the file first. Say whether a rebuild has started or finished.
- If a tab is an export from a system that's already connected, read the live connection instead. Keep comparisons between the export and live data in chat, unless the user wants them on a page.
- If the lines already exist from an earlier import or a cfo.ai export, update those variables. See "Updating from a newer version".
- In comparison tables, read the rebuilt variables. Don't type copies of their values.
- An export whose only formulas are subtotals, such as a bank export, an aging report or a timesheet, is source data. Load it with `[[connect-data-sources]]`.

## Which sheets to cover

- Cover the visible sheets, and any hidden cells they read.
- Cover a hidden sheet only if the user names it. List every other hidden sheet in the source map as hidden.

## Survey the workbook

- Before you read the file, describe only how you plan to work. After you survey it, report its structure and scope. Say that a section matches only after you've reconciled it.
- Make a source map. For each sheet, record the range, purpose, periods, attachment ID (`runway-file-...`) and where it will go: a page and its variables, a CSV, or an existing connection and query. List each sheet after the sheets it reads.
- Give each sheet its own page with the same name, and each labeled section its own table. Raw transaction tabs and tabs repeated for each item are the exceptions. The table below covers them.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| In the workbook | In cfo.ai |
| --- | --- |
| Raw rows (`>200` fixed values) | A clean CSV with one row per record. Put each quantity in its own column, and name the date column for what it is, not `Date`. Load it with `edit_integrations` (`ingest_csv`) and map it with a saved query (`[[connect-data-sources]]`). To label items that already exist, use `edit_dimension_mappings` (`map`) on an imported column |
| Editable inputs | Typed cells. Keep the exact inputs, dated changes and zeros |
| The same rows, tabs or columns repeated for each item | One variable split by a shared dimension, on one page |
| Account or category lookups | Dimension mappings (`[[map-imported-records]]`), not filters in formulas |
| Repeated exact lookups by position, other than account or category lookups | Number the positions in source order on a shared dimension. For each range, key and search direction, reuse one variable that holds the first (`min`) or last (`max`) matching position, and read the whole row or column from it. Check duplicates, missing keys, results that fill several cells and overrides against the workbook |
| Case selectors, case tabs or columns such as `FY26 Budget` | Scenarios that share variables and `Date`, never a dimension that adds up. Look at the existing scenarios first |
| Subtotals and totals | Formulas that you check against the workbook, never typed inputs. Keep parent rows that have their own postings |

- Reconcile to the close date in the source. If you move `Last close` to match, tell the user. Never stretch `Actuals` into the forecast to make numbers match. Keep data from after the close separate from projections.
- Spread an annual value across months only if there's a rule for it.
- Keep the workbook's operands, constants, date windows and methods. If the source holds only values, build editable logic and tell the user.
- When a range covers one variable, write one aggregate over the items and a relative or fixed date window. For example, `SUM(C7:N8)`, read from month `K11` for cost lines `A` and `B`, becomes:

```formula
sum(`Cost`$[`Cost line` in {"A", "B"}, Date.Month in [-8]:[3]])
```

## Build and check one sheet at a time

1. Save the source map and import record on a summary page in `Main`. Name the `runway-file-...` ID there. Show the map in chat before you build.
2. Build the sheets one at a time, in source-map order. Sheets built at the same time share a lock and can time out.
3. Check later rows and columns, subtotals, edges, actuals, forecasts and scenarios. If neighboring formulas reveal a bug in the workbook, report the source value and the corrected value.
4. On that summary page, create a table called exactly `Workbook tie-out`, with no dates. Give it the four objects below, named after this file, even for the first import. Never write to another import's objects.
   - As the last write for each sheet, add one check for every table: its total or last row, at the first and last period. If the table has no dates, check it once. Checks from step 3 don't add rows.
   - If the user asks you to check every cell, load the file's values as raw rows that only the check reads.
5. A sheet is finished only when its workbook values have been typed in from the current file. Without those rows it's unfinished, even if its tables exist. Skip sheets that are excluded or have nothing to check.
6. Report what you built, your assumptions, the bugs you corrected and anything you couldn't map. For each sheet, give the number of cells checked, the differences and their causes.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Object | Example name | What it holds |
| --- | --- | --- |
| Cell dimension | `Workbook cell (Wholesale plan)` | One item per checked cell, named by sheet and address (`P&L!N24`) |
| Workbook value | `Workbook value (Wholesale plan)` | The value in the workbook. Type it again after each update |
| cfo.ai value | `cfo.ai value (Wholesale plan)` | A formula that reads the rebuilt variable |
| Difference | `Tie-out difference (Wholesale plan)` | The cfo.ai value minus the workbook value, saved once as the default for all rows |

### Resuming or running in the background

- To resume in any chat, read the source map and `Workbook tie-out`. Skip finished sheets, and continue the first unfinished one from its existing tables. If a background task stopped, use `edit_tasks` (`retry`).
- For a background build with `edit_tasks`, survey and map the workbook in chat first. Put the map, the tie-out instructions and the rule for a finished sheet in `brief`. Then chain these steps:

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Stage | What it covers |
| --- | --- |
| 1. Foundation | `Date`, `Last close`, dimensions, mappings, scenarios, the summary page in `Main` and the source map |
| 2. Sheets | One step per sheet, chained with `depends_on`. Combine neighboring sheets if there are too many steps. If a sheet needs one that isn't built yet, use a temporary input and note it |
| 3. Across sheets | Replace the temporary inputs with live formulas. Check the links between sheets, the statements, cash and scenarios. Report the results for each sheet |

## Updating from a newer version

1. Compare each section with the earlier attachment named in the source map. Apply sections that were added or removed, and changes to tables, formulas and CSVs. Keep the user's edits in sections that didn't change, and keep their explicit rules everywhere.
2. In the source map, update the entries that changed and the attachment ID. Keep the other entries and the user's rules.
3. Update the existing `Workbook tie-out` table in `Main`. Don't add check tables or text about checks to any page.
   - If the table shares its cell dimension or variables with another import, move only this file's rows into new objects named after this file. Point the table at them, and remove those rows from the shared set.
   - To tell which rows belong to this file, check whether each row's cfo.ai value reads a variable on this file's pages. Sheet names such as `P&L` repeat across files.
   - Write only to objects this table reads, and keep their names. Older imports use plain names. If two objects share a name, use the `Name#hex` ref, such as `Workbook value#a3f`.
   - For each rebuilt sheet, replace all of this file's earlier rows, including history that has built up. Keep the rows for sheets that didn't change and are still in the source.
4. For each sheet, report the checked cells: the workbook value, the cfo.ai value, and whether a difference is a choice you kept or is unexplained.
5. If an update was interrupted, compare again and skip the sections that already match.
