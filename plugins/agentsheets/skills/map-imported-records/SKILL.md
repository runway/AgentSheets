---
name: map-imported-records
description: Use when formulas read imported records, or when source accounts, customers or departments map to reporting groups.
---

# Map imported records

`[[build-model]]` covers formulas and tables. `[[connect-data-sources]]` covers connections and syncs.

## Look at the data first

- Start with `inspect_source_data` (`profile`), not a `SELECT * LIMIT 100`.
- For data that is synced again and again, look at a preview before you add anything up. If the same rows repeat at each sync date, they show the current state again. If the rows differ, they are history.

## Read imported records

- An imported variable aggregates a source column. Use `sum(<runway:exttables/550e8400-e29b-41d4-a716-446655440000/columns/Amount>)` for rows that add up, such as a transaction ledger. Use `last(<column>)` for observations, such as a balance.
- `preferred_time_property` decides which period each row falls in, and the order that `first` and `last` use.
- When a source repeats the same records at each sync, filter to one snapshot month, such as `ObservedAt.Month = this.Date.Month` or `date(2025, 11, 1)`. A plain read picks one observation per period. A `$` read adds up every snapshot unless you filter it.
- A rule that only aggregates one source column, with no range, reads rows up to `Last close`. The result says so in `after_last_close`. To read later rows too, add `default_formulas.forecast: "sum(<column>)"`. Any other `[]` formula covers every period.
- A nested source dimension shows only the combinations found in the source rows. Rows with no value appear under `empty:None`.
- If the user chooses a different rule from the imported one, record it on the import summary page: the table, the rule, the reason and the `runway-file-...` ID. Later file updates then keep it.
- People can't see QuickBooks IDs (`TRANSACTION_ID`, `ID`) in QuickBooks. Identify a transaction by its type, date, payee, amount, account, memo and document number.
- QuickBooks P&L and Balance Sheet figures follow the `accounting_basis` in `inspect_integrations`. Cash basis leaves out unpaid bills. Changing the basis rewrites history.

## Map records to groups

- If transaction uploads overlap, merge the files into one dedicated connection, as described in [[connect-data-sources]]. Formulas can then use one set of imported variables. Keep source IDs, and keep manual overrides by their full business key. Keep the two sides of a transfer separate. Flag conflicts you can't resolve.
- Classify recurring records once, from source fields, and use that for both totals and breakdowns. Keep the assignments and exceptions in dimension mappings. Add the entity and effective period to the key when they matter. List IDs in a formula only for a one-time selection.
- Map source keys to reporting groups with a `catch_all`. For example, map `Account -> Bucket`, or departments from several sources to `Department`.
- Read imported variables by group with `sum(Amount[Bucket = "COGS"])`. For variables you wrote, follow the mapping from the key: `sum(Amount$[Account.Bucket = this.Bucket, Date.Month = this.Date.Month])`. You can chain mappings, as in `this.Project.SourceTeam.Team`.
- When a table is split by a mapped dimension, formulas that another group saved on the same source key don't split automatically. If the result leaves some groups out, read them with `next`. Tell the user where the mapping comes from and which groups aren't split. Ask once how each should split, and keep the saved amounts until they answer.

## Check that everything is mapped

- When a new period or batch arrives, compare each group's members with the source records that belong in it. Include groups defined by filters in existing formulas. Check earlier periods and overrides too. A catch-all group can absorb missed records without changing the total.
- When you refresh or reconcile a mapped report, compare every source key that should count with all saved pairs and rules (`inspect_dimension_mappings`). Find the keys that fall into the catch-all before you net reversals. The total, or the number of exceptions, can match when the keys are different.
- Match source and report detail by stable ID. Reconcile amounts across every period, currency and business line in the request. If you couldn't finish a comparison, say it's unverified.
- Report keys and amounts that don't match separately from records you can't identify. A similar name alone doesn't prove a match.
- If the user said a discrepancy must block publishing, tell them what they need to decide and stop. Don't save anything to that scenario, even confirmed matches. Otherwise, map only confirmed matches that are part of the request.
- After a source refresh or mapping edit, rerun every affected check on the current data, including ones that passed before. Check the breakdown and totals again before you say they agree.
