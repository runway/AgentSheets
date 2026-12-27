---
name: build-model
description: Use when building, refreshing, reconciling, editing or debugging a model's tables, formulas, dimensions, rollups or scenarios.
---

# Build the model

One shared model backs each workspace, with tables as views. Variable names, formulas, and values belong to the model, and row order, formatting, and breakdowns belong to each table block.

- Pass `new: true` when a report reuses a name for a distinct concept. Plain names reuse a variable without overwriting settings, and `#hex` refs overwrite shared defaults.
- Read dependents before deleting a variable or dimension. Do not re-confirm deletes the user requested, limit `force` to objects they named, and never delete system `Date`.
- Calls in the same step run concurrently. Sequence dependent writes across steps, or bundle table layout and formulas in one `edit_table_blocks` (`create`) call.

Read the skill for each part before you build it:

- `[[model-financial-statements]]`: P&L, balance sheet, cash flow, cash forecasts, ratios and budget versus actuals.
- `[[model-headcount-and-pay]]`: employees, hiring plans, headcount and payroll.
- `[[model-debt-and-valuation]]`: loans, leases, accrued interest, day counts, discounted cash flows and valuation.
- `[[map-imported-records]]`: formulas over imported records, and mappings from source accounts to reporting groups.

## Building from a source document

- For complex calculations, build a live check beside your other working papers. Derive a control total directly from the original records, independently of the model's formulas and mappings. Show the modeled total, the difference and any exclusions, and read the results before building on them.
- Where interpretations conflict, calculate both at the first point where they differ. Use the source definitions, units and coverage to decide. State the choice.
- Count the values in each supplied series before using it. A series as long as the horizon counted at a finer grain, such as 36 values for a three-year quarterly model, holds data at that grain: aggregate it by summing flows and taking closing balances. The count decides when labels disagree.
- A rule applies inside the limits of what it measures: a share of a whole stops at 100% and a count stops at zero. A formula in the source does not lift these limits, so hold a share at 100% when its growth rule would carry it past. A note does not resolve an impossible value.
- The timeline has only the periods the source defines. A window, block or lookup that reaches past either end uses only the periods inside the timeline, whatever length the source gives it. Do not calculate a value for a date outside it, as a period or as a supporting figure.
- Apply a rule as the source states it, to everything its wording covers. Do not narrow it to a subset or add a driver the source did not name.
- Lines the source lists separately are separate amounts. Do not treat one as already inside another unless the source says so.
- A value the source gives period by period is final for that period, so apply a general inflation or growth rate only to values given once.
- An event dated on the first day of a period is in place for that whole period. When the source defines its own calendar, such as 12 months of 30 days, measure every time fraction with it, including discounting stubs.

## How the model works

Running example: monthly listening service with tiers (`Lark`, `Chorus`) and territories (`Southgate`, `Eastmere`).

### Cells, formulas, and ranges

- A cell holds one variable at one item per dimension (plus period if dated). Put editable assumptions in input cells and calculated series in formulas, never grids of repeated literals. Single-cell overrides pin one cell, and clearing restores the default formula and rollups.
- A formula condition sets its `Date` grain (`Month`, `Day`, etc.). `Actuals` and `Forecast` split at `Last close`, so write both when a rule spans the horizon. Put post-close events in `Forecast` and disclosed closed-period estimates in `Actuals` without moving `Last close`.
- `Last close` never moves automatically. When a later period closes, move it to the latest closed period end at the scenario calendar grain (quarter end if quarterly) without asking unless the user asked to keep it unchanged. Report the move and its undo.
- Before moving `Last close`, check input coverage in the periods switching ranges and read dependent outputs there and in the forecast. Compare the same outputs after the move and any repairs.
- Trace warnings and new errors. Before reporting recovery, check the inputs behind totals for missing actuals. Distinguish confirmed zeros from gaps without guessing amounts.

### Carry-forward formulas

- For imported variables, keep `[-1]` recurrences on `Forecast` only because an `Actuals` rule replaces source reads across `Actuals`. In the first `Forecast` month, `[-1]` reads the last `Actuals` input, imported value, or `Actuals` rule (`0` if absent).
- For manually entered balances, seed the opening value in the last `Actuals` month and write the `[-1]` carry-forward rule on both `Actuals` and `Forecast`. Typed values win in their month, and moving `Last close` preserves the rule (`Forecast`-only rules read `0` in newly closed months):

```formula
`Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory])
```

- In `Actuals`, rules also run before the seed (calendar month 1 reads an empty `[-1]`). Return `NULL` when `[-1]` is null to keep earlier months blank (same for opening cash + `Net Cash Flow`):

```formula
if(`Weekly listeners`[-1] = null, NULL, `Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory]))
```

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Empty/null case | Value | Pattern |
| --- | --- | --- |
| Unset date/text | `null` (`End Date = null` is true) | `a = null` |
| Unset numeric | `0` | `iferror(x / y, NULL)` |
| Blank raw column | `null` (`last` = `null`, `count` skips) | `(a = null and b = null) or a = b` |
| `SUM` over all-blank rows | `0` (`count` counts `0`) | Guard zero denominators with `iferror` |

### Reads, lookups, and breakdowns

- Plain names read at the current cell address. If an input has fewer dimensions (e.g., `Weekly listeners` by `Territory × Month`, no tier), a relative read at `Chorus × Eastmere × March` returns `0`. Pin only the input's address with `$`:
  - Dated 1D: `` `Weekly listeners`$[Territory = this.Territory, Date.Month = this.Date.Month] ``
  - Timeless 1D: `` `Tier fee`$[`Listening tier` = this.`Listening tier`] ``
- Row formulas also run on breakdown lines without their own rule. A coarser `$` read repeats per child, so a `SUM` parent adds one copy per child.
- Drop outer dimensions deliberately when reading scoped variables (``sum(`R&D Expense`$[Account in any, Date.Month = this.Date.Month])``).
- Brackets override named address dimensions and inherit the rest (`` `Listening revenue`[Territory = "Eastmere"] ``, ``sum(`Listening revenue`[Territory in any])``). Predicates accept expressions like ``Date.Month = startofmonth(`Last Snapshot Month`$)``.
- Outside `where`, bare `Dim` equals `this.Dim`. Inside `where`, bare `Dim` is the candidate record and `this.Dim` is the current cell.
- Filtering another dimension keeps the row's drilled address. Filtering the row's own dimension (`sum(Amount[Account in {"A", "B"}])`) replaces it and repeats the total on every row.
- Put standing rules in `child_defaults` at the target level so future items inherit them. Leaf `child_defaults` generates `level_default_sync` sums up each parent.
- `PERCENTAGE` breakdowns never sum children or fall back to `0` on leaves. Parents evaluate on totals when all leaf inputs exist on the parent (`Profit / Revenue`). For typed rates, mixed rules, or `this.Dim`, write a weighted formula or dateless row `formula`.
- Set `summary: "NONE"` on a child column to run the row formula on its grouped header.

### Time, rollups, and offsets

- System `Date` drives the calendar so forecast periods exist before data lands. Match fiscal-year labels (`FY26`) to existing month labels.
- Dated rules run at base grain (usually `Month`) and roll up (`SUM` flows, `LAST` balances, counts, or rates via `rollup` or `set_time_rollup`, `AVERAGE` period means). Write ratios (``iferror(`Listening revenue` / `Paying listeners`, NULL)``) as a dateless row `formula` so every grain evaluates directly.
- Compare with `dateadd` or `average(Revenue[Date.Month in [-3]:[-1]])`. Prorate `[Subscription in any, Date.Month in any]` by `(datedif(start, end, "D") + 1) / daysin(Date.Month, "month")`.

## Worked build

Timeless input tables:

```
{"create": {"tables": [
  {"name": "Tier assumptions", "rows": [{"dimension": "Listening tier", "items": ["Lark", "Chorus"]}], "columns": [{"variable": "Tier fee"}, {"variable": "Uptake rate"}], "values": {"columns": ["Tier fee", "Uptake rate"], "rows": [["Lark", 20, 0.04], ["Chorus", 50, 0.01]]}},
  {"name": "Territory assumptions", "rows": [{"dimension": "Territory", "items": ["Southgate", "Eastmere"]}], "columns": [{"variable": "Listener growth"}], "values": {"columns": ["Listener growth"], "rows": [["Southgate", 0.02], ["Eastmere", 0.03]]}}]}}
```

Dated count table (seed in last `Actuals` month `2026-08`, growth on both ranges, `rollup: "LAST"`):

```
{"create": {"tables": [{"name": "Listening", "columns": [{"time": "MONTH"}],
 "rows": [{"variable": "Weekly listeners", "breakdown": ["Territory"], "rollup": "LAST",
   "child_defaults": [{"dimension": "Territory",
     "actuals": "if(`Weekly listeners`[-1] = null, NULL, `Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory]))",
     "forecast": "`Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory])"}]}],
 "values": {"columns": ["2026-08"], "rows": [["Weekly listeners[Southgate]", 100000], ["Weekly listeners[Eastmere]", 60000]]}}]}}
```

Downstream breakdown (pins coarser inputs with `$`, auto-generates parent sums, dateless ratio across levels and grains):

```
{"create": {"tables": [{"name": "Paid listening", "columns": [{"time": "MONTH"}], "rows": [
  {"variable": "Paying listeners", "breakdown": ["Listening tier", "Territory"], "rollup": "LAST",
   "child_defaults": [{"dimension": "Territory",
     "actuals": "`Weekly listeners`$[Territory = this.Territory, Date.Month = this.Date.Month] * `Uptake rate`$[`Listening tier` = this.`Listening tier`]",
     "forecast": "`Weekly listeners`$[Territory = this.Territory, Date.Month = this.Date.Month] * `Uptake rate`$[`Listening tier` = this.`Listening tier`]"}]},
  {"variable": "Listening revenue", "breakdown": ["Listening tier", "Territory"], "rollup": "SUM",
   "child_defaults": [{"dimension": "Territory", "actuals": "`Paying listeners` * `Tier fee`$[`Listening tier` = this.`Listening tier`]",
     "forecast": "`Paying listeners` * `Tier fee`$[`Listening tier` = this.`Listening tier`]"}]},
  {"variable": "Revenue per payer", "breakdown": ["Listening tier", "Territory"],
   "formula": "iferror(`Listening revenue` / `Paying listeners`, NULL)"}]}]}}
```

Verify: first `Forecast` month grows from seed (not 0), `Chorus × Eastmere` Sep = `61,800 × 0.01 × 50 = 30,900`, `Chorus` = sum of both territories.

## Which formula applies

- Relative `[...]` claims the named depth and deeper (`[Stage in any]` reaches stage, owner, and deal). Exact `$[...]` claims only that depth.
- A parent sum fanning into child cells without a finer rule causes `#CIRC!`.
- `child_defaults` on a pinned row (`Scoping`) saves `[Stage = "Scoping", Owner in any]`. On an open axis (`Total[Stage][Owner]`) it saves `[Stage in any, Owner in any, Deal in any, Date.Month in any]`.
- Debug via `inspect_table_blocks` (`formulas`, `inherited_from`, `formula_origins`, `include_inputs`, `comparison: "none"`). Unparseable expressions return `#ERROR!`, and unparseable conditions match nothing.

Precedence from highest to lowest:

1. Exact `$[...]` over relative `[...]`.
2. More dimensions over fewer, then `[]`.
3. Pinned `= "Won"` over set `in {...}`, then `in any` or `where`.
4. Newest saved rule over older, then source or zero.

## Tables, pages, and scenarios

- Put variables on rows and `Date` on columns for time series. Put record keys on rows and fields on columns for record tables, and filter large tables.
- Show requested fields. Otherwise show up to 12 fields, or for wider sources up to 12 identifying or actionable fields (key, date, counterparty, amount, status, owner) with remaining audit fields on a second keyed table.
- Set `window` explicitly when dates are named and apply `format_updates` at the broadest scope. Set units, scale, and decimal places on the table block so the page and Excel export match while values keep source precision.
- Distinguish internal tie-outs (`Assets - Liabilities - Equity = 0`, `Cash change - Net Cash Flow = 0`, `Sum of parts - Total = 0`) from external reasonableness checks comparing headline outputs against independent market benchmarks, peer comparables, or explicit domain ranges rather than internal tautologies.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Page type | Placement |
| --- | --- |
| Deliverables (forecast, dashboard, tracker, report, schedule, tie-out) | Create or reuse its own page with tables beside visuals. Extend existing report tables for new periods unless asked for a new report. |
| Supporting checks | Reuse a checks page or create or reuse top-level `Ari's working papers` in `Main`, never a deliverable or report page. For work confined to one scenario, keep checks there too. Pass the chosen scenario on every call, name each check's source scenario, and keep other blocks. |
| Requested pages | Create the requested separate page as asked. |

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Case | Structure |
| --- | --- |
| Coexisting options | Switches or dated inputs in one plan |
| Mutually exclusive alternatives | Scenarios |
| Coexisting segments | Dimensions |
| What-if questions | Temporary scenario unless asked to keep |

- Test different inputs for a target in temporary snapshots. Only if the user requests a change, verify the result against current data and save the final inputs in each requested scenario.
- Default new pages, tables, baselines, reports and models to `workspace_default` (`Main`). Use the named scenario or the screen or chat scenario for edits to its assumptions. Name the target scenario on every write.
- For a live projection that must stay out of existing scenarios, create a new scenario and build there. For file-only work, skip scenario and page creation.
- Live scenarios inherit unchanged base work (imports are shared read-only). Fix factual errors in the owning scenario, then name and offer to fix overridden copies.
- Disclose in opening and closing replies when the target differs from the screen or chat scenario, and note `workspace_default` ripple effects.
- Update existing inputs to keep formulas intact, and report resulting values and moved closed periods. For forecast-only moves, edit dated `Forecast` cells or Forecast-only inputs so timeless inputs do not shift history.
- Delete temporary or check scenarios (`edit_scenarios` `delete`) and restore temporary shared test inputs before ending the turn.
- Prefer monthly or yearly grain over daily when results match. Use general `Date` or `this.Dim` formulas over per-period copies, extract repeated sub-expressions into helper variables, and use saved queries (`ingest_csv`) over hundreds of cell rules.

## Checking sources and disclosures

- Inspect workbook tabs and connected sources before asking unanswered business questions.
- For contradictions, cite saved value, table, variable, segments, period, and corrected value. When a figure measures the same thing as an earlier chat figure (including before restart or rebuild), name the earlier figure and split the difference into data or input versus method changes.
- Check `status: "applied"` readbacks across start, mid, and end periods on mid-window changes (hire, termination, rate change, FX) plus coarse rollups, and verify record cells against source facts (salaried month = annual / 12).
- For a bottom-up rollup, vary one child’s local adjustment alone in a temporary snapshot. Check the expected parent change and unchanged siblings. A shared input can bypass the adjustment.
- For attached workbooks, identify formula cells, recompute headline outputs independently from literal inputs, and reconcile against `inspect_table_blocks` readbacks and recalculated Excel outputs before delivery.
- Before `deliver_files` on Excel workbooks, run `cfoai_workbook.recalculate_workbook`, inspect `[ERROR]` and `[CHECK]` diagnostics, fix genuine defects, and re-run. When editing a person's workbook, pass it as `baseline` and never restyle their sheets to clear a diagnostic. Omit `baseline` if they asked for a new look.

## Modeling the business

These defaults apply when you design a company's model. A document that defines the calculation overrides them.

- Full builds deliver connected revenue, costs, staffing, and cash (default 12 months history + 24 months forecast), Base/Upside/Downside scenarios, one shared controls page, research-grounded dimensional depth, and keyed records and placeholders (`Software Engineer 2`).
- In a full build, the first page is about the whole company, even when one choice prompted the request. It draws how the company makes its money in Canvas, as one interactive picture people can run it from (`[[build-visualizations]]`). The choice gets a page of its own. Once it is finished, a closing `present_guide` walkthrough traces the numbers through every page.
- Partial builds deliver only the requested piece on its own or existing pages. Add extra scenarios, simulators, or walkthroughs only when asked, and offer a broader build in chat.
- Model hires, cohorts, capex, contracts, and financings as dated records so date shifts move downstream lines automatically, never flat smooth curves:

```formula
if(`Build Date` <> null and startofmonth(`Build Date`) = Date.Month, `Project Capex`, 0)
```

- An asset serves only for its useful life. Replace it like for like when that life ends, unless the source says to replace only as needed or retires the capacity.
- Match business mechanics (SaaS: opening, additions, churn, ending × ARPU) and keep bookings, recognized revenue, billings, and cash distinct. Split deals into Bookings (won, close month), Open / Weighted pipeline (open, expected close month, leaf `Amount * Probability`), and Lost (if asked). Disclose ownerless deals and stage mappings. Multiply at the deal leaf (`child_defaults` on `Total[Stage][Owner]`) so parents sum weighted deals instead of summed amounts × summed probabilities:

```formula
if(startofmonth(`Expected close`) = Date.Month, Amount * Probability, 0)
```

- Separate COGS from OpEx (R&D, S&M, G&A) driven by operational units.

### Precision and reporting conventions

- Keep full floating-point precision in intermediate formulas and apply `ROUND(...)` only when asked. State `"rounded to N decimals"` only on cells or sheets using `ROUND(...)`, and `"displayed to N decimals, full precision retained in formulas"` elsewhere.
- Before building, verify output definitions, units, period timing (beginning vs. end of period), day-count or stub conventions, and sign conventions from the request, template labels, or existing formulas.
- A question that asks how much was paid, used or spent takes a positive amount, whatever sign the model row carries.
- A question that names a line takes the sign the source gives that line. A cost the source states as a positive amount is answered positive, and a line the source shows negative stays negative.

### Forecast checks

- When sources hold historical values or worked rows, back-test candidate forecast rules and metric definitions (`Actual - Implied = 0`) on a period where competing definitions diverge before locking formulas.
- Before reporting forecasts, compare every variable to its last 3 actual months on the same definition (Q1 booked costs, collections, debtor/creditor days, targeted KPIs) and quantify any step change or gap with months and source (user instruction, recorded change, or none found).
- Stress-test editable inputs on a disposable copy by driving a divisor to zero and extending a schedule one period past its range to confirm error-free, un-truncated behavior.
- Balance and cash checks prove arithmetic only. A complete forecast also needs account-level forecasts and a run-rate check.
- Link the page and state method, key assumptions, commitments, coverage gaps, and additive versus restated rows.

Full grammar, operators, and functions: `[[formula-reference]]`.
