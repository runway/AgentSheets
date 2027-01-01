---
name: model-financial-statements
description: Use when building or checking a P&L, balance sheet, cash flow statement, cash forecast, financial ratios or budget versus actuals.
---

# Model financial statements

`[[build-model]]` covers formulas and tables. `[[map-imported-records]]` covers imported ledgers.

## Definitions

Use these unless the source or the user defines them differently:

- `Gross Profit = Revenue - COGS`. Leave out other operating income.
- `EBITDA` and `FFO` add back every operating D&A line.
- Per-share metrics use `Net Income Attributable to Common`.
- `ROE` is that income over average `Common Equity`, which is total equity less noncontrolling interests and preferred stock.
- Quick assets are cash, short-term investments and net accounts receivable.

## P&L

- Map ledger accounts to `Bucket`, and keep `Unclassified` visible.
- Calculate `Gross Profit` and `Operating Profit` from the statement variables. Nest `Account` under each statement line.
- When revenue changes, check each period that it still equals the sum of its components.

## Balance sheet

- Set `rollup: "LAST"` on `Total assets`, `Total liabilities` and `Total equity`. Include the provider's `Net Income` and `Retained Earnings`. Leave out `Section` subtotals.
- Check that `Assets = Liabilities + Equity` in every period. If they differ, report the amount, period and accounts.
- In equity, include current-period Net Income once, even after it moves to Retained Earnings.

## Cash flow statement

- Check each period that opening cash plus net cash flow equals the cash on the balance sheet.
- For the direct method, classify bank movements. For the indirect method, start from Net Income, then adjust for noncash items and changes in operating working capital other than cash.
- Count gross cash capex once.
- Show each line by its effect on cash, whatever the line is called. An increase in an asset is negative. An increase in a liability or in equity is positive.
- If the source doesn't say where a line belongs, current operating balances are operating, long-term assets are investing, and long-term liabilities, debt and equity are financing. A balance driven by revenue or operating cost is operating.
- For debt and equity, only cash received and paid counts as a financing flow. Check actuals against bank or journal entries. Explain each balance change with cash flows and noncash movements, and flag anything you can't explain.
- To work out forecast flows for accounts other than cash, take the change between calculated closing balances, starting from the last actual close. Leave out noncash changes such as transfers. If an account has no forecast, report the gap.

## Changing or combining statements

- When you add entity reports, check that each eligible posting counts once across the groups the user asked for. Flag anything missing or duplicated.
- After eliminations, check each period against a consolidated statement or source total that doesn't come from those reports.
- If an edit doesn't say which row a range ends on, stop before the next separate section. Ask only if the layout leaves more than one likely end.
- Forecast on the account lines, and let parents add them up. If some lines are blank, ask before you replace a total.
- For a use-of-proceeds schedule with expected outcomes, use a record table. Put each investment's linked period amounts and its intended result in separate columns on the same row. Check that the added uses equal the funding sources.

## Cash forecasts

Before you model loans, leases, accrued interest, discounted cash flows or a valuation, read `[[model-debt-and-valuation]]`.

Start with opening cash. Add dated flows for operations, working capital, capex, debt and financing. Give the exact date cash runs short, or say it stays positive for the whole forecast.

### Collections

- For overdue collections, use open balances from the live accounting system before CRM data, which lags.
- For credit sales, reconcile revenue to billings. Calculate collections and closing receivables from opening balances, invoices, terms and adjustments.
- Before you combine separate forecasts, measure how much they differ in timing and scope.
- An open invoice or bill balance is as of the source's last sync. For a later close, bring it forward with the invoices, bills, credits and payments since then. Otherwise, leave it out of confirmed cash and tell the user.

### Payments

- Before you adjust forecast cash, trace each obligation through earnings, working capital and scheduled payments. Match by payment or invoice ID, and keep installments separate. Match by contract and period only when that points to one obligation.
- When a match is confirmed, correct its amount or date. Add payments that are missing. Flag overlaps you aren't sure about. Equal amounts alone don't prove a match.
- When payment dates change, check that the installments still add up to the fee for each contract term, including renewals. Check the service period separately, and recognize expenses on the model's accounting basis.
- Trace supplier payments to invoices, terms and cash movements. A ratio in days can't tell you when something was received, due or paid.
- Check bank postings against opening cash. Forecast only the part of each payment that hasn't left the account. If you aren't sure a payment has settled, flag it. Don't assume it leaves on the first day.
- Keep scheduled payment dates or windows. For payments in transit, use the date the bank should debit them. Tell the user which dates are estimates, including due dates you used because there was no payment schedule.

### Funding and cash cycles

- If unclear terms would change your funding advice, confirm them, or show the result for each reasonable reading.
- When a scenario moves payments, compare it with the original scenario each period: cumulative payments, debt draws and cash.
- For cash cycles, match each balance to its flow for the same segment and period. Calculate consolidated ratios from totals. If you average segment cycles, use the weights the user asked for. Otherwise use sales shares, and tell the user.

## Budget versus actuals

- Compare plan and actuals over the latest complete period they share, using the existing mappings. `Variance = Actual - Plan`.
- For variance %, use the convention in the request or template. If there isn't one, use `Variance / abs(Plan)` when Plan isn't `0`.
- When you compare scenarios, check which one is subtracted from which.
- Check each side against its own source total, so that every account counts once.
