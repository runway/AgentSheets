---
name: build-model
description: Use when building, refreshing, reconciling, editing or debugging tables, formulas, dimensions, mappings, rollups, scenarios, statements, cash or BvA.
---

# Build the model

One shared model backs each workspace, with tables as views. Variable names, formulas, and values belong to the model, and row order, formatting, and breakdowns belong to each table block.

- Pass `new: true` when a report reuses a name for a distinct concept. Plain names reuse a variable without overwriting settings, and `#hex` refs overwrite shared defaults.
- Read dependents before deleting a variable or dimension. Do not re-confirm deletes the user requested, limit `force` to objects they named, and never delete system `Date`.
- Calls in the same step run concurrently. Sequence dependent writes across steps, or bundle table layout and formulas in one `edit_table_blocks` (`create`) call.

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
{"action": "create", "name": "Tier assumptions", "rows": [{"dimension": "Listening tier", "items": ["Lark", "Chorus"]}], "columns": [{"variable": "Tier fee"}, {"variable": "Uptake rate"}], "values": {"columns": ["Tier fee", "Uptake rate"], "rows": [["Lark", 20, 0.04], ["Chorus", 50, 0.01]]}}
{"action": "create", "name": "Territory assumptions", "rows": [{"dimension": "Territory", "items": ["Southgate", "Eastmere"]}], "columns": [{"variable": "Listener growth"}], "values": {"columns": ["Listener growth"], "rows": [["Southgate", 0.02], ["Eastmere", 0.03]]}}
```

Dated count table (seed in last `Actuals` month `2026-08`, growth on both ranges, `rollup: "LAST"`):

```
{"action": "create", "name": "Listening", "columns": [{"time": "MONTH"}],
 "rows": [{"variable": "Weekly listeners", "breakdown": ["Territory"], "rollup": "LAST",
   "child_defaults": [{"dimension": "Territory",
     "actuals": "if(`Weekly listeners`[-1] = null, NULL, `Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory]))",
     "forecast": "`Weekly listeners`[-1] * (1 + `Listener growth`$[Territory = this.Territory])"}]}],
 "values": {"columns": ["2026-08"], "rows": [["Weekly listeners[Southgate]", 100000], ["Weekly listeners[Eastmere]", 60000]]}}
```

Downstream breakdown (pins coarser inputs with `$`, auto-generates parent sums, dateless ratio across levels and grains):

```
{"action": "create", "name": "Paid listening", "columns": [{"time": "MONTH"}], "rows": [
  {"variable": "Paying listeners", "breakdown": ["Listening tier", "Territory"], "rollup": "LAST",
   "child_defaults": [{"dimension": "Territory",
     "actuals": "`Weekly listeners`$[Territory = this.Territory, Date.Month = this.Date.Month] * `Uptake rate`$[`Listening tier` = this.`Listening tier`]",
     "forecast": "`Weekly listeners`$[Territory = this.Territory, Date.Month = this.Date.Month] * `Uptake rate`$[`Listening tier` = this.`Listening tier`]"}]},
  {"variable": "Listening revenue", "breakdown": ["Listening tier", "Territory"], "rollup": "SUM",
   "child_defaults": [{"dimension": "Territory", "actuals": "`Paying listeners` * `Tier fee`$[`Listening tier` = this.`Listening tier`]",
     "forecast": "`Paying listeners` * `Tier fee`$[`Listening tier` = this.`Listening tier`]"}]},
  {"variable": "Revenue per payer", "breakdown": ["Listening tier", "Territory"],
   "formula": "iferror(`Listening revenue` / `Paying listeners`, NULL)"}]}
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

## Imported records, sources, and mappings

- Run `inspect_source_data` (`profile`) first for row count, column types, `values_present`, and 5 sample rows. Avoid `SELECT * LIMIT 100` dumps.
- Imported variables aggregate columns (`sum(<runway:exttables/550e8400-e29b-41d4-a716-446655440000/columns/Amount>)` for additive rows, `last(<column>)` for observations). `preferred_time_property` sets calendar placement and `first`/`last` order.
- Relative reads aggregate one observation per period. Using `$` over a restated source sums all snapshots unless filtered.
- Un-ranged single-column source reads return `after_last_close` and stop at `Last close`. Add `default_formulas.forecast: "sum(<column>)"` for post-close rows (other `[]` expressions span all periods).
- Sum transaction ledgers. For restated syncs, inspect preview first (identical rows across stamps mean repeated current state, differing rows mean history) and filter by snapshot month (`ObservedAt.Month = this.Date.Month` or `date(2025, 11, 1)`).
- Timeless rosters (`Employment ID` rows, no `Date`) show `last(...)` current state. Monthly staffing (`Date` columns) tracks each employee’s jobs separately on `[`Employment ID` in any]` and sums active positions on `[]`.
- For changing departments, avoid `$` in `Actuals` or read dated `Department in Force`:

```formula
sum(`Active Positions`$[`Employment ID` where `Department in Force`$[`Employment ID` = `Employment ID`, Date.Month = this.Date.Month] = this.Department, Date.Month = this.Date.Month])
```

- Multiply at the deal leaf (`child_defaults` on `Total[Stage][Owner]`) so parents sum weighted deals instead of summed amounts × summed probabilities:

```formula
if(startofmonth(`Expected close`) = Date.Month, Amount * Probability, 0)
```

- Nested source dimensions show only present combinations (missing return `empty:None`).
- For overlapping transaction uploads, merge files per [[connect-data-sources]] into a dedicated connection so formulas reuse one set of imported variables. Preserve source identifiers and manual overrides by full business key, keeping transfer legs distinct. Flag unresolved conflicts.
- Classify recurring records once from source fields for both totals and breakdowns. Store assignments and exceptions in dimension mappings, including entity and effective period in the key when needed. Reserve literal ID lists for one-time selections.
- Map source keys to reporting groups (`Account -> Bucket`, multi-source departments -> `Department`) with a `catch_all`. Read imported variables with `sum(Amount[Bucket = "COGS"])` or authored variables via key hop (`sum(Amount$[Account.Bucket = this.Bucket, Date.Month = this.Date.Month])`, chaining as `this.Project.SourceTeam.Team`).
- Drop outer dimensions deliberately when reading scoped variables (``sum(`R&D Expense`$[Account in any, Date.Month = this.Date.Month])``).
- Formulas saved by another group on the same source key stay unsplit in a mapped-dimension table. Read omitted groups via `next`.
- Note the source and unsplit groups below the table in the same turn using `edit_pages` `add_text` (`after_block`) or `update_text` (page or text block ref). Ask once how each splits and hold saved amounts until the user answers.

### Verify mapping coverage

When a new period or batch arrives, compare each group’s members with eligible source records, including groups defined by existing formula filters. Check prior periods and overrides too. A residual group can absorb omissions without changing the total.

When refreshing or reconciling a mapped report, compare every eligible source key with all saved pairs and rules (`inspect_dimension_mappings`). Identify keys reaching the fallback before netting reversals. Equal totals or unchanged exception counts can hide different keys.

- Match source and report detail by stable ID. Reconcile amounts across all requested periods, currencies and business lines. Mark incomplete comparisons unverified.
- Report unmatched keys and amounts separately from missing or ambiguous identities. Similar names alone cannot confirm a match.
- If an unresolved discrepancy blocks publication under the user’s instructions, report the decision needed and stop. Do not save even confirmed matches to the affected scenario. Otherwise map only confirmed matches within scope.
- After a source refresh or mapping edit, rerun every affected check in scope, including previous passes, against current data. Recheck the breakdown and totals before reporting agreement.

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
| Supporting checks | Reuse a checks page or create or reuse top-level `Ari's working papers` in `Main`, never a deliverable or report page. Pass `Main` on every call, name each check's source scenario, and keep other blocks. |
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
- Put new pages, tables, baselines, reports, and models in `workspace_default` (`Main`) unless the user names a scenario or edits screen or chat scenario assumptions. Name the target scenario on every write.
- Live scenarios inherit unchanged base work (imports are shared read-only). Fix factual errors in the owning scenario, then name and offer to fix overridden copies.
- Disclose in opening and closing replies when the target differs from the screen or chat scenario, and note `workspace_default` ripple effects.
- Update existing inputs to keep formulas intact, and report resulting values and moved closed periods. For forecast-only moves, edit dated `Forecast` cells or Forecast-only inputs so timeless inputs do not shift history.
- Delete temporary or check scenarios (`edit_scenarios` `delete`) and restore temporary shared test inputs before ending the turn.
- Prefer monthly or yearly grain over daily when results match. Use general `Date` or `this.Dim` formulas over per-period copies, extract repeated sub-expressions into helper variables, and use saved queries (`ingest_csv`) over hundreds of cell rules.

## Checking sources and disclosures

- Inspect workbook tabs and connected sources before asking unanswered business questions.
- When overriding imported rules, record table, chosen rule, reason, and `runway-file-...` ID on the import summary page so future file updates preserve it.
- For contradictions, cite saved value, table, variable, segments, period, and corrected value. When a figure measures the same thing as an earlier chat figure (including before restart or rebuild), name the earlier figure and split the difference into data or input versus method changes.
- QuickBooks IDs (`TRANSACTION_ID`, `ID`) do not appear in QuickBooks UI, so cite type, date, payee, amount, account, memo, and doc number. P&L and Balance Sheet follow `accounting_basis` from `inspect_integrations` (cash omits unpaid bills, and basis changes rewrite history).
- Check `status: "applied"` readbacks across start, mid, and end periods on mid-window changes (hire, termination, rate change, FX) plus coarse rollups, and verify record cells against source facts (salaried month = annual / 12).
- For a bottom-up rollup, vary one child’s local adjustment alone in a temporary snapshot. Check the expected parent change and unchanged siblings. A shared input can bypass the adjustment.
- For attached workbooks, identify formula cells, recompute headline outputs independently from literal inputs, and reconcile against `inspect_table_blocks` readbacks and recalculated Excel outputs before delivery.
- Before `deliver_files` on Excel workbooks, run `cfoai_workbook.recalculate_workbook`, inspect `[ERROR]` and `[CHECK]` diagnostics, fix genuine defects, and re-run. When editing a person's workbook, pass it as `baseline` and never restyle their sheets to clear a diagnostic. Omit `baseline` if they asked for a new look.

## Modeling the business

These defaults apply when you design a company's model. A document that defines the calculation overrides them.

- Full builds deliver connected revenue, costs, staffing, and cash (default 12 months history + 24 months forecast), Base/Upside/Downside scenarios, one shared controls page, research-grounded dimensional depth, keyed records and placeholders (`Software Engineer 2`), a Canvas simulator, and a `present_guide` walkthrough.
- Partial builds deliver only the requested piece on its own or existing pages. Add extra scenarios, simulators, or walkthroughs only when asked, and offer a broader build in chat.
- A headcount or payroll model is one piece: a current roster with pay, plus monthly headcount and prorated payroll driven by each record's start and end dates. Build all of it unless the user narrows the request.
- Model hires, cohorts, capex, contracts, and financings as dated records so date shifts move downstream lines automatically, never flat smooth curves:

```formula
if(`Build Date` <> null and startofmonth(`Build Date`) = Date.Month, `Project Capex`, 0)
```

- An asset serves only for its useful life. Replace it like for like when that life ends, unless the source says to replace only as needed or retires the capacity.

- Match business mechanics (SaaS: opening, additions, churn, ending × ARPU) and keep bookings, recognized revenue, billings, and cash distinct. Split deals into Bookings (won, close month), Open / Weighted pipeline (open, expected close month, leaf `Amount * Probability`), and Lost (if asked). Disclose ownerless deals and stage mappings.
- Separate COGS from OpEx (R&D, S&M, G&A) driven by operational units. Key monthly staffing by employment record or cohort. Use `Active Positions` (`1` per active job or the active cohort count, else `0`) for prorated monthly pay:

```formula
if(`Start Date` <> null and startofmonth(`Start Date`) <= Date.Month and (`End Date` = null or startofmonth(`End Date`) >= Date.Month), `Active Positions` * (`Annual Pay` / 12) * (datedif(if(`Start Date` > Date.Month, `Start Date`, Date.Month), if(`End Date` <> null and `End Date` < eomonth(Date.Month, 0), `End Date`, eomonth(Date.Month, 0)), "D") + 1) / daysin(Date.Month, "month"), 0)
```

- For monthly `Headcount`, assign `1` per `Employee ID` with any active job, else `0`, then sum across people.
- Size a hiring plan against monthly staffing and annual headcount assumptions for the company and relevant departments. Label department counts based on assumed shares as estimates.
- For a company-wide plan, reconcile opening headcount plus hires minus departures to month-end headcount. Show replacement hires separately from net growth, even when headcount stays flat.
- Prorate pay for everyone active during the month, including midmonth departures.
- For specific roles, check which hires the forecast already includes and keep the requested scope.
- When one employee holds multiple jobs, match each to payroll by employment ID or employer and effective dates. Preserve approved splits and source priority. For ambiguous matches or unexplained reuse, show the records and amounts and leave the affected allocation unchanged until the user confirms it.
- Before confirming staffing totals, compare each saved table block’s visible employees and roles with eligible jobs for that period. Include second jobs and approved splits within the requested item filters.
- Gate payroll comparisons at close on independent coverage checks per employer and period. Match expected and posted records both ways at the available detail. Distinguish confirmed zero pay and approved exclusions from missing records.
- Estimate pay with role-level rates (person-level only from sourced or user facts, disclose estimates). Include taxes and benefits, and keep contractors, unpaid founders (`0`), uncategorized departments, and currencies explicit.
- Before reporting payroll, flag any planned hire matching a roster or payroll record by name or role + start month. Open the reply with that pair and each monthly pay, state totals after, and keep both until the user decides.

### Precision and reporting conventions

- Keep full floating-point precision in intermediate formulas and apply `ROUND(...)` only when asked. State `"rounded to N decimals"` only on cells or sheets using `ROUND(...)`, and `"displayed to N decimals, full precision retained in formulas"` elsewhere.
- Before building, verify output definitions, units, period timing (beginning vs. end of period), day-count or stub conventions, and sign conventions from the request, template labels, or existing formulas.
- A question that asks how much was paid, used or spent takes a positive amount, whatever sign the model row carries.
- A question that names a line takes the sign the source gives that line. A cost the source states as a positive amount is answered positive, and a line the source shows negative stays negative.

### Day counts, accruals, and discounting

- For accruals, split the timeline wherever the balance or rate changes. Measure the exposure of each balance from the contractual time elapsed at its start and end. Check a transaction inside a reporting period against an independent calculation of what had accrued by that date, and follow any explicit allocation rule.
- To measure the time in years between two dates, as when discounting a dated cash flow, use `yearfrac` with the basis of the stated day count. The Act/Act and 30/360 rules below set how interest accrues over a period; they do not replace that measure.
- For interest accrued over a period under Act/Act, divide the period's days that fall in each calendar year by the length of that year, 365 or 366. `yearfrac` with basis `1` divides a period that ends on 1 January after a leap year by 365, so count the days and the year length directly.
- Under 30/360, every month counts 30 days. When the accrual is spread over calendar days, each day accrues 1/360, a 31st day accrues nothing, and the last day of February takes the days that remain to 30.
- A business-day count follows the calendar of the instrument's market. Count its market holidays as non-business days, including those that are not legal holidays.
- In a periodic model, discount the cash flow of period n by n periods, so month n is n/12 of a year. Count days only for a stub that starts or ends inside a period, or when the source names a day count.
- When the source dates no period ends, the periods run from the valuation basis date, so forecast period n ends n periods after it.

### Budget and variance checks

- Built-in variance percentages divide the difference by the absolute value of the baseline. Check the subtraction order for scenario comparisons. For example, actual −80 versus plan −100 gives `(-80 - (-100)) / ABS(-100) = 20%` when subtracting plan from actual.
- On Budget vs. Actuals comparisons, the budget's lines are the frame. Map each actual line the budget covers to a budget line, and rebuild each subtotal on the budget's composition before taking a variance. Where the budget has a residual line such as other costs, actual lines of that kind that it does not itemise belong there.
- Reconcile each side to its own source total so every account counts once. When the budget stops at a subtotal such as operating profit, compare down to that subtotal and name the actual lines below it that the comparison leaves out.

### Forecast checks

- When sources hold historical values or worked rows, back-test candidate forecast rules and metric definitions (`Actual - Implied = 0`) on a period where competing definitions diverge before locking formulas.
- Stress-test editable inputs on a disposable copy by driving a divisor to zero and extending a schedule one period past its range to confirm error-free, un-truncated behavior.

### Debt and cash

- Before adjusting forecast cash, trace each obligation through earnings, working capital and scheduled payments. Match by payment or invoice ID, distinguishing installments. Fall back to contract and period only when they identify one obligation.
- Add missing payments and adjust amounts or dates for confirmed matches. Flag uncertain overlaps. Equal amounts alone cannot establish a match.
- When payment dates change, reconcile installments to each contract term’s fee, including renewals. Check service coverage separately and recognize expenses on the model’s accounting basis.
- If uncertain terms change funding advice, confirm them or quantify each plausible interpretation. When a scenario shifts payments, compare cumulative payments, debt draws and cash each period with the original scenario.
- For cash cycles, match each balance to the corresponding flow for the same segment and period. Calculate consolidated ratios from totals. For a weighted average of segment cycles, use the requested weights or default to sales shares and label the basis.
- Trace supplier payments to invoices, terms and cash movements. Ratios expressed in days cannot establish receipt, due or payment dates.
- Verify cash waterfall and debt sweep priority from source facts. Solve same-period average-balance revolver interest in closed form to prevent `#CIRC!`, and verify cash and revolver invariants every period.
- Roll a loan forward as opening balance plus interest plus draws less repayments.
- Where the source repays a loan only from surplus cash, no payment is due on it. Its interest stays in its balance, and neither cash nor another facility pays it. The surplus then repays balances in the order the source states.
- A revolving credit facility is the balancing line. Calculate its draw last and let it cover any shortfall in the payments above it, up to its limit. Record a payment as missed, deferred or converted only for the part the facility cannot cover.
- A minimum cash balance is a level the facility restores, at the step where the source ranks it. Payments ranked before that step draw on all cash and the unused facility. Only payments ranked after it, such as distributions, wait until cash is above the minimum.
- Measure arrears against the schedule. The amount due on a payment date is what returns the balance to its scheduled closing balance: the installment falling due plus everything unpaid before it. Use that amount wherever payments are capped, shared between claims of equal rank, or tested.
- A loan balance dropping to zero without a matching repayment or documented adjustment is a gap. Do not rely on zero forecast payments until you explain the drop.
- Reconcile each outstanding loan across `Last close` against lender statements or independent accounting records. Flag unsupported balances. Trace opening principal, draws, capitalized charges, principal repayments and adjustments into the forecast.
- Separate interest from principal in cash payments and past debits from future payment terms.
- Check bank postings against opening cash. Forecast only the portion of each payment still to leave the account. Flag uncertain settlement instead of assuming a first-day debit.
- Keep scheduled payment dates or windows. For payments in transit, use the expected bank debit date. Label estimates, including due dates used when no payment schedule exists.

### Financial statements

- When adding entity reports, check that each eligible posting contributes once across the requested groups. Flag omissions and duplicates. Reconcile each period after eliminations to a consolidated statement or source total derived independently of those reports.
- If a statement edit omits the last row of a range, stop before the next distinct section. Ask where to stop only if the layout leaves multiple plausible endpoints.
- Unless source facts or instructions differ, set `Gross Profit = Revenue - COGS` (excluding other operating income), and add back all operating D&A lines for `EBITDA` and `FFO`.
- Use `Net Income Attributable to Common` for per-share metrics. `ROE` is that income over average `Common Equity`, which is total equity less noncontrolling interests and preferred stock. In net profit margin and return on assets, net income is the amount after noncontrolling interests and before preferred dividends.
- Quick assets are cash, short-term investments and net accounts receivable.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Statement | Rules |
| --- | --- |
| Cash | Opening cash plus dated operating, working-capital, capex, debt, and financing flows. Prefer live accounting open balances over lagging CRM for overdue collections, and state the exact cash constraint date (or positive across horizon). |
| P&L | Map ledger accounts to `Bucket` (keep `Unclassified` visible), compute `Gross Profit` and `Operating Profit` over statement variables, and nest `Account` beneath. |
| Balance Sheet | Set `rollup: "LAST"` on `Total assets`, `Total liabilities`, and `Total equity` (include provider `Net Income` and `Retained Earnings`, exclude `Section` subtotals). Verify `Assets = Liabilities + Equity` every period and report any residual's amount, period, and accounts. To derive forecast flows from accounts other than cash, compare successive calculated closing balances starting at the last actual close. Exclude noncash changes such as transfers and flag missing forecasts as gaps. |
| Cash Flow | Reconcile opening cash plus net cash flow to Balance Sheet cash each period. For the direct method, classify bank movements. For the indirect method, adjust Net Income for noncash items and changes in operating working capital excluding cash. Count gross cash capex once. |

- Reconcile revised revenue with existing components each period. For credit sales in cash forecasts, reconcile revenue to billings and calculate collections and closing receivables from opening balances, invoices, terms and adjustments. Quantify timing and scope differences before combining independent forecasts.
- For debt and equity, report only cash receipts and payments as financing flows. Verify actuals against bank or journal entries. Reconcile balance changes to cash flows and noncash movements. For equity, include current-period Net Income once, even when transferred to Retained Earnings. Flag unexplained differences.
- Every cash flow line carries its cash effect, whatever its name: an increase in an asset is negative, and an increase in a liability or in equity is positive. A question about the change or growth of a balance takes that cash flow line.
- Unless the source assigns a line, current operating balances are operating, long-term assets are investing, and long-term liabilities, debt and equity are financing. A balance driven by revenue or operating cost is operating.
- A right-of-use asset and its lease liability arise without cash. Unless the source places it, net the asset's movement into the financing line that holds the lease liability, not into capital expenditure, investing or a line of its own. That line then shows the cash paid on leases.
- Carry a share class at shares outstanding times its stated price per share, unless the source defines the balance another way.

- Forecast on account lines while keeping parent total sums. Ask before replacing a total if lines are blank.
- Before reporting forecasts, compare every variable to its last 3 actual months on the same definition (Q1 booked costs, collections, debtor/creditor days, targeted KPIs) and quantify any step change or gap with months and source (user instruction, recorded change, or none found).

### Valuation

- In an iterative WACC, the equity weight is the equity value the same DCF returns at the valuation date. Iterate until the two agree.
- NOPAT is EBIT times one minus the tax rate, whatever the sign of EBIT. A rule that floors income tax at zero applies to the income statement's tax line.
- In a comparables valuation, the company being valued is not one of its own peers. Leave it out of the peer statistics even when its row sits in the same table.

### Budget versus actuals and delivery

- Align plan and actuals over the latest complete shared period using existing mappings (`Variance = Actual - Plan`). Use the requested or template variance-% convention, or `Variance / abs(Plan)` when unspecified and Plan != `0`.
- Balance and cash checks prove arithmetic only. A complete forecast also needs account-level forecasts and a run-rate check.
- Link the page and state method, key assumptions, commitments, coverage gaps, and additive versus restated rows.

Full grammar, operators, and functions: `[[formula-reference]]`.
