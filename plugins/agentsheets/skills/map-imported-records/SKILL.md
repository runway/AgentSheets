---
name: map-imported-records
description: Use when formulas read imported records, or when source accounts, customers or departments map to reporting groups.
---

# Map imported records

`[[build-model]]` covers formulas and tables, and `[[connect-data-sources]]` covers connections and syncs.

## Read imported records

- Run `inspect_source_data` (`profile`) first for row count, column types, `values_present`, and 5 sample rows. Avoid `SELECT * LIMIT 100` dumps.
- Imported variables aggregate columns (`sum(<runway:exttables/550e8400-e29b-41d4-a716-446655440000/columns/Amount>)` for additive rows, `last(<column>)` for observations). `preferred_time_property` sets calendar placement and `first`/`last` order.
- Relative reads aggregate one observation per period. Using `$` over a restated source sums all snapshots unless filtered.
- Un-ranged single-column source reads return `after_last_close` and stop at `Last close`. Add `default_formulas.forecast: "sum(<column>)"` for post-close rows (other `[]` expressions span all periods).
- Sum transaction ledgers. For restated syncs, inspect preview first (identical rows across stamps mean repeated current state, differing rows mean history) and filter by snapshot month (`ObservedAt.Month = this.Date.Month` or `date(2025, 11, 1)`).
- Nested source dimensions show only present combinations (missing return `empty:None`).
- When overriding imported rules, record table, chosen rule, reason, and `runway-file-...` ID on the import summary page so future file updates preserve it.
- QuickBooks IDs (`TRANSACTION_ID`, `ID`) do not appear in QuickBooks UI, so cite type, date, payee, amount, account, memo, and doc number. P&L and Balance Sheet follow `accounting_basis` from `inspect_integrations` (cash omits unpaid bills, and basis changes rewrite history).

## Map records to groups

- For overlapping transaction uploads, merge files per [[connect-data-sources]] into a dedicated connection so formulas reuse one set of imported variables. Preserve source identifiers and manual overrides by full business key, keeping transfer legs distinct. Flag unresolved conflicts.
- Classify recurring records once from source fields for both totals and breakdowns. Store assignments and exceptions in dimension mappings, including entity and effective period in the key when needed. Reserve literal ID lists for one-time selections.
- Map source keys to reporting groups (`Account -> Bucket`, multi-source departments -> `Department`) with a `catch_all`. Read imported variables with `sum(Amount[Bucket = "COGS"])` or authored variables via key hop (`sum(Amount$[Account.Bucket = this.Bucket, Date.Month = this.Date.Month])`, chaining as `this.Project.SourceTeam.Team`).
- Formulas saved by another group on the same source key stay unsplit in a mapped-dimension table. Read omitted groups via `next`.
- Note the source and unsplit groups below the table in the same turn using `edit_pages` `add_text` (`after_block`) or `update_text` (page or text block ref). Ask once how each splits and hold saved amounts until the user answers.

## Verify mapping coverage

When a new period or batch arrives, compare each group’s members with eligible source records, including groups defined by existing formula filters. Check prior periods and overrides too. A residual group can absorb omissions without changing the total.

When refreshing or reconciling a mapped report, compare every eligible source key with all saved pairs and rules (`inspect_dimension_mappings`). Identify keys reaching the fallback before netting reversals. Equal totals or unchanged exception counts can hide different keys.

- Match source and report detail by stable ID. Reconcile amounts across all requested periods, currencies and business lines. Mark incomplete comparisons unverified.
- Report unmatched keys and amounts separately from missing or ambiguous identities. Similar names alone cannot confirm a match.
- If an unresolved discrepancy blocks publication under the user’s instructions, report the decision needed and stop. Do not save even confirmed matches to the affected scenario. Otherwise map only confirmed matches within scope.
- After a source refresh or mapping edit, rerun every affected check in scope, including previous passes, against current data. Recheck the breakdown and totals before reporting agreement.
