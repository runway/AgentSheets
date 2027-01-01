---
name: build-model
description: Use when building, refreshing, reconciling, editing or debugging a model's tables, formulas, dimensions, rollups or scenarios.
---

# Build the model

Each workspace has one shared model, and tables are views of it. A variable's name, formulas and values belong to the model. Row order, formatting and breakdowns belong to each table.

Read the skill for each part before you build it:

- `[[model-financial-statements]]`: P&L, balance sheet, cash flow, cash forecasts, ratios and budget versus actuals.
- `[[model-headcount-and-pay]]`: employees, hiring plans, headcount and payroll.
- `[[model-debt-and-valuation]]`: loans, leases, accrued interest, day counts, discounted cash flows and valuation.
- `[[map-imported-records]]`: formulas over imported records, and mappings from source accounts to reporting groups.

## Changing an existing model

- A plain name reuses the existing variable and keeps its settings. A `#hex` ref overwrites its shared settings. If a report uses the same name for something different, pass `new: true`.
- Update existing inputs so the formulas stay intact. Report the new values and any closed periods that changed. If only the forecast should change, edit dated `Forecast` cells or Forecast-only inputs, because changing a timeless input also changes history.
- If someone accepts the layout but rejects an assumption you made, keep the table and fix the formulas in place. Trace the assumption to every total it affects, and check that it no longer drives the forecast.
- When someone asks for simpler, cleaner or shorter, give them less. Remove or merge redundant controls, variables, dimensions and formula steps, and keep the results the same in every period. Say what you removed. Hiding or moving something isn't removing it.
- Before you delete a variable or dimension, read what depends on it. If the user asked for the delete, don't ask again. Use `force` only on objects they named.
- Calls in the same step run at the same time. If one write depends on another, put them in separate steps, or send a table's layout and formulas together in one `edit_table_blocks` (`create`) call.

## How the model works

The examples use a monthly listening service with two tiers (`Lark`, `Chorus`) and two territories (`Southgate`, `Eastmere`).

### Cells and periods

- A cell holds one variable's value for one item in each dimension, plus a period if it's dated.
- Put editable assumptions in input cells and calculated series in formulas. Never fill a grid with repeated typed numbers.
- Typing over one cell changes only that cell. Clearing it brings back the formula and its rollups.
- A formula's condition sets its `Date` grain, such as `Month` or `Day`.
- `Actuals` runs up to `Last close`. `Forecast` starts in the next period at the table's grain, which defaults to `calendar.granularity`. If a rule applies to the whole timeline, write it for both.
- Put events after the close in `Forecast`. If you estimate a closed period, put the estimate in `Actuals`, tell the user, and leave `Last close` where it is.
- Keep the model small. Use monthly or yearly periods instead of daily when the results match. Write one general formula with `Date` or `this.Dim` instead of a copy for each period. Move repeated calculations into helper variables. Use a saved query (`ingest_csv`) instead of hundreds of cell rules.

### Moving Last close

- `Last close` never moves on its own. When a later period closes, move it to the end of the latest closed period at the scenario's calendar grain, such as quarter end for a quarterly calendar. Don't ask first, unless the user wanted it unchanged. Report the move and how to undo it.
- Before you move it, check that inputs cover the periods that will switch from forecast to actuals. Read the outputs that depend on them, in those periods and in the forecast. Read the same outputs again after the move and after any repairs, and compare.
- Trace every warning and new error. Before you say it's fixed, check the inputs behind the totals for missing actuals. Separate confirmed zeros from gaps, and don't guess amounts.

### Formulas that carry forward

`[-1]` reads the previous period.

- **Imported variables:** use `[-1]` only in the `Forecast` rule, because an `Actuals` rule replaces the imported values. In the first `Forecast` month, `[-1]` reads the last `Actuals` value, whether it was typed, imported or calculated. If there isn't one, it reads `0`.
- **Balances typed by hand:** type the opening value in the last `Actuals` month, and write the `[-1]` rule for both `Actuals` and `Forecast`. The typed value wins in its own month. If the rule covers only `Forecast`, months read `0` once they close:

```formula
`Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory])
```

- The `Actuals` rule also runs in the months before the opening value, where `[-1]` is empty. Return `NULL` there so those months stay blank. Do the same for opening cash + `Net Cash Flow`:

```formula
if(`Weekly listeners`[-1] = null, NULL, `Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory]))
```

### Blank values

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| What's blank | What it reads as | What to write |
| --- | --- | --- |
| A date or text | `null`, so `End Date = null` is true | `a = null` |
| A number | `0` | `iferror(x / y, NULL)` when you divide by it |
| A raw imported column | `null`. `last` returns `null` and `count` skips it | `(a = null and b = null) or a = b` to compare two columns |
| Every row in a `SUM` | `0`, and `count` counts that `0` | `iferror` when you divide by it |

### Reading other variables

- A plain name reads the value at the current cell's address. If the input has fewer dimensions than the cell, that read returns `0`. For example, `Weekly listeners` has a territory and month but no tier, so reading it from `Chorus × Eastmere × March` returns `0`. Use `$` and name only the input's own dimensions:
  - Dated: `` `Weekly listeners`$[Territory = this.Territory, Date.Month = this.Date.Month] ``
  - Timeless: `` `Tier fee`$[`Listening tier` = this.`Listening tier`] ``
- Without `$`, brackets change the dimensions you name and keep the cell's others: `` `Listening revenue`[Territory = "Eastmere"] `` or ``sum(`Listening revenue`[Territory in any])``. Conditions can contain expressions, such as ``Date.Month = startofmonth(`Last Snapshot Month`$)``.
- To leave out some of the cell's dimensions on purpose, use `$` and name only the ones you need: ``sum(`R&D Expense`$[Account in any, Date.Month = this.Date.Month])``.
- Filtering by another dimension keeps the row's own address. Filtering by the row's own dimension replaces it, so `sum(Amount[Account in {"A", "B"}])` shows the same total on every account row.
- Inside `where`, a plain `Dim` is the record being tested and `this.Dim` is the current cell. Outside `where`, both mean the current cell.

### Breakdowns and totals

- Nesting a dimension under a variable breaks it down, and each parent defaults to the `sum(...)` of its children. A dimension beside record rows shows a mapped field instead.
- Put standing rules in `child_defaults` at the level they apply to, so items added later follow them. Rules at the lowest level also create a sum for each parent, marked `level_default_sync`.
- A row's formula also runs on any breakdown line without a rule of its own. If the formula uses `$` to read a less detailed input, every child shows the full amount, and a `SUM` parent adds it once per child.
- `PERCENTAGE` breakdowns never add up their children, and their lowest lines never fall back to `0`. A parent calculates from its own totals when every input exists at its level, as in `Profit / Revenue`. For typed rates, mixed rules or `this.Dim`, write a weighted formula or a dateless row `formula`.
- To run the row's formula on a grouped column header, set `summary: "NONE"` on the child column.

### Dates and rollups

- The system `Date` sets the calendar, so forecast periods exist before any data arrives. Match fiscal-year labels such as `FY26` to the month labels already there.
- Dated rules run at the base grain, usually `Month`, then roll up. Use `SUM` for flows, `LAST` for balances, counts or rates, and `AVERAGE` for period averages. Set this with `rollup` on a new variable or `set_time_rollup` on an existing one.
- Write ratios as a dateless row `formula`, so every month, quarter and year is calculated directly: ``iferror(`Listening revenue` / `Paying listeners`, NULL)``.
- To compare with earlier periods, use `dateadd` or a trailing average such as `average(Revenue[Date.Month in [-3]:[-1]])`.
- To prorate, write the rule at `[Subscription in any, Date.Month in any]` and multiply by `(datedif(start, end, "D") + 1) / daysin(Date.Month, "month")`.

## Worked example

Two input tables with no dates:

```
{"create": {"tables": [
  {"name": "Tier assumptions", "rows": [{"dimension": "Listening tier", "items": ["Lark", "Chorus"]}], "columns": [{"variable": "Tier fee"}, {"variable": "Uptake rate"}], "values": {"columns": ["Tier fee", "Uptake rate"], "rows": [["Lark", 20, 0.04], ["Chorus", 50, 0.01]]}},
  {"name": "Territory assumptions", "rows": [{"dimension": "Territory", "items": ["Southgate", "Eastmere"]}], "columns": [{"variable": "Listener growth"}], "values": {"columns": ["Listener growth"], "rows": [["Southgate", 0.02], ["Eastmere", 0.03]]}}]}}
```

A dated count. The opening value is typed in `2026-08`, the last `Actuals` month. Growth is written for both ranges, and the rollup is `LAST`:

```
{"create": {"tables": [{"name": "Listening", "columns": [{"time": "MONTH"}],
 "rows": [{"variable": "Weekly listeners", "breakdown": ["Territory"], "rollup": "LAST",
   "child_defaults": [{"dimension": "Territory",
     "actuals": "if(`Weekly listeners`[-1] = null, NULL, `Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory]))",
     "forecast": "`Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory])"}]}],
 "values": {"columns": ["2026-08"], "rows": [["Weekly listeners[Southgate]", 100000], ["Weekly listeners[Eastmere]", 60000]]}}]}}
```

Variables that use those inputs. `$` names only each input's own dimensions, and the parents add up on their own. The ratio has no dates, so it works at every level and grain:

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

Check that the first `Forecast` month grows from the opening value and isn't 0. `Chorus × Eastmere` in September should be `61,800 × 0.01 × 50 = 30,900`, and `Chorus` should be the sum of both territories.

## Which formula wins

When several rules cover the same cell, compare them in this order:

1. An exact rule, `$[...]`, beats a relative one, `[...]`.
2. A rule that names more dimensions beats one that names fewer. `[]` names none, so it comes last.
3. One item (`= "Won"`) beats a set (`in {...}`), a set beats a `where` condition, and `where` beats `in any`.
4. The newest saved rule beats older ones. With no rule, the cell shows source data or zero.

What each rule covers:

- `[...]` covers the level it names and everything below it, so `[Stage in any]` reaches stage, owner and deal. `$[...]` covers only the exact combination it names, and so does `$[]`.
- Row, column and nested-dimension defaults are calculated separately for each segment and can read outside the table. More specific formulas and typed values override them.
- `child_defaults` saves a different condition depending on the row. On a row fixed to `Scoping`, it saves `[Stage = "Scoping", Owner in any]`. On an open breakdown such as `Total[Stage][Owner]`, it saves `[Stage in any, Owner in any, Deal in any, Date.Month in any]`.

To debug, use `inspect_table_blocks` with `formulas`, `inherited_from`, `include_inputs` and `comparison: "none"`. A formula that can't be parsed returns `#ERROR!`. A condition that can't be parsed matches nothing.

## Tables and pages

- For a time series, put variables on rows and `Date` on columns. For a list of records, put record keys on rows and fields on columns. Filter large tables.
- Show the fields the user asked for. If they didn't say, show up to 12. For wider sources, choose the ones that identify a record or help someone act on it, such as key, date, counterparty, amount, status and owner. Put the remaining audit fields in a second table with the same key.
- When the user names dates, set `window` to match. Apply `format_updates` at the broadest scope that fits.
- Set units, scale and decimal places when you create the table, so the page and the Excel export match. Examples are `20%`, `$27.5B`, `1.2x` and whole numbers. The values keep their source precision.
- Put rows in business order. Indent components under bold subtotals. Set rows that don't add up, such as margins, in italics or apart.
- Use colors the same way everywhere: green for favorable, red for unfavorable, light fills for subtotals, blue for editable inputs, and a consistent color for each dimension.
- Group sidebar pages by subject, with consistent icons and colors.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Page | Where it goes |
| --- | --- |
| A deliverable, such as a forecast, dashboard, tracker, report, schedule or tie-out | Its own page, new or existing, with tables beside visuals. Add new periods to the existing report tables unless the user asks for a new report. |
| Supporting checks | An existing checks page, or a top-level page in `Main` called `Ari's working papers`. Never a deliverable or report page. If the work is in only one scenario, keep its checks there too. Pass that scenario on every call, say which scenario each check reads, and leave other blocks alone. |
| A separate page the user asked for | Create it as asked. |

## Scenarios

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Situation | What to use |
| --- | --- |
| Options that can happen together | Switches or dated inputs in one plan |
| Alternatives where only one can happen | Scenarios |
| Segments that exist together | Dimensions |
| A what-if question | A temporary scenario, unless asked to keep it |

- Put new pages, tables, baselines, reports and models in `workspace_default` (`Main`). To edit a scenario's assumptions, use the one the user named, or else the one on screen or in the chat. Name the target scenario on every write.
- If your target isn't the scenario on screen or in the chat, say so in your opening and closing replies. Say how changes to `workspace_default` affect other scenarios.
- A live scenario inherits anything it hasn't changed from its base, and imports are shared and read-only. Fix a factual error in the scenario that owns it. Then name the scenarios with their own copy, and offer to fix those too.
- To find inputs that reach a target, test them in temporary snapshots. Save them only if the user asked for a change. Check the result against current data first, then save the final inputs in each scenario they asked for.
- Before you end the turn, restore any shared inputs you changed for a test.

## Checking the work

- Look through workbook tabs and connected sources before you ask the user a business question.
- For complex calculations from a source document, build a live check with your working papers. Calculate a control total straight from the original records, without the model's formulas or mappings. Show the model's total, the difference and anything excluded. Read the results before you build on them.
- Ask for the cells you want to check in the write's `readback`. Read separately only for rows it leaves out.
- After a change partway through the timeline, such as a hire, termination, rate change or FX change, look for `status: "applied"`. Check a period at the start, middle and end, plus the quarterly or yearly totals. Check records against the source. For example, a salaried month is the annual amount / 12.
- For a total built from the bottom up, change one child's own adjustment in a temporary snapshot. Check that the parent changes by the expected amount and the other children don't change. A shared input can bypass the adjustment.
- A tie-out shows only that the model agrees with itself, as in `Assets - Liabilities - Equity = 0`, `Cash change - Net Cash Flow = 0` or `Sum of parts - Total = 0`. To check that results are reasonable, compare headline outputs with an independent market benchmark, similar companies or a known range.
- For an attached workbook, find its formula cells and recalculate the headline outputs yourself from the typed inputs. Before delivery, compare them with the `inspect_table_blocks` readbacks and the recalculated Excel file.
- Before you send an Excel workbook with `deliver_files`, run `cfoai_workbook.recalculate_workbook` and act on what it reports. If you edited someone's workbook, pass the original as `baseline` on every run, unless they asked for a new look. Without it, your copy loses their column widths and row heights.
- When you report a contradiction, give the saved value, table, variable, segments, period and corrected value.
- When a figure measures the same thing as one you gave earlier in the chat, name the earlier figure, even if it came before a restart or rebuild. Say how much of the difference comes from new data or inputs, and how much from a change in method.

## Designing a company's model

Follow these defaults unless a document defines the calculation.

- A full build connects revenue, costs, staffing and cash, with 12 months of history and 24 months of forecast by default. Include Base, Upside and Downside scenarios and one shared controls page. Base the dimensions on research. Give records keys, and use placeholders such as `Software Engineer 2`.
- In a full build, make the first page about the whole company, even if one choice prompted the request. Give it an interactive Canvas picture of how the company makes its money. Put the choice on its own page. Once the picture is finished, close with a `present_guide` walkthrough that traces the numbers through every page.
- In a partial build, deliver only what was asked, on its own page or an existing one. Add extra scenarios, simulators or walkthroughs only when asked. Offer a broader build in chat.
- If no sources are connected, build closed months, rosters and customer tables from what the user gave you or from estimates. Say which are estimates.
- Separate COGS from OpEx (R&D, S&M, G&A), and drive them from operating units.
- Follow how the business works. For SaaS, that's opening customers, additions, churn, and ending customers × ARPU. Keep bookings, recognized revenue, billings and cash separate.
- Model hires, cohorts, capex, contracts and financings as dated records, never as flat or smooth curves. When a date moves, everything that depends on it then moves too:

```formula
if(`Build Date` <> null and startofmonth(`Build Date`) = Date.Month, `Project Capex`, 0)
```

### Sales pipeline

- **Bookings:** won deals, in the month they closed.
- **Open and weighted pipeline:** open deals, in the month they're expected to close. Weighted pipeline is `Amount * Probability` for each deal.
- **Lost:** only if asked.

Say which deals have no owner and how you mapped the stages. Multiply at the deal level, with `child_defaults` on `Total[Stage][Owner]`, so parents add up weighted deals. Otherwise they multiply summed amounts by summed probabilities:

```formula
if(startofmonth(`Expected close`) = Date.Month, Amount * Probability, 0)
```

### Precision, units and signs

- Before you build, confirm the output definitions, units, period timing (start or end of period), day-count or stub rules, and signs. Use the request, the template's labels or the existing formulas.
- Keep full precision in formulas, and use `ROUND(...)` only when asked. Say `"rounded to N decimals"` only about cells or sheets that use `ROUND(...)`. Everywhere else, say `"displayed to N decimals, full precision retained in formulas"`.
- If a question asks how much was paid, used or spent, answer with a positive amount, whatever sign the model uses.
- If a question names a line, use the sign the source gives that line, positive or negative.

### Forecast checks

- If the source has past values or worked examples, test each possible forecast rule and metric definition against them (`Actual - Implied = 0`). Use a period where the definitions give different answers. Do this before you settle on a formula.
- Before you report a forecast, compare every variable with its last 3 actual months, using the same definition. Look at items such as Q1 booked costs, collections, debtor and creditor days, and targeted KPIs. For any jump or gap, give the size, the months and the cause: a user instruction, a recorded change, or none found.
- Test editable inputs on a temporary copy. Set a divisor to zero, and extend a schedule one period past its range. Nothing should show an error or get cut off.
- Balance and cash checks prove only the arithmetic. A complete forecast also needs a forecast for each account and a run-rate check.
- When you report, link the page. State the method, key assumptions, commitments and coverage gaps, and say which rows are additive and which are restated.

For the full formula syntax, operators and functions, see `[[formula-reference]]`.
