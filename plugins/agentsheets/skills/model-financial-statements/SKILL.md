---
name: model-financial-statements
description: Use when building or checking a P&L, balance sheet, cash flow statement, cash forecast, financial ratios or budget versus actuals.
---

# Model financial statements

`[[build-model]]` covers formulas and tables, and `[[map-imported-records]]` covers imported ledgers.

## Financial statements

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

## Cash forecasts

Before modeling loans, leases, accrued interest, discounted cash flows or a valuation, read `[[model-debt-and-valuation]]`.

- Before adjusting forecast cash, trace each obligation through earnings, working capital and scheduled payments. Match by payment or invoice ID, distinguishing installments. Fall back to contract and period only when they identify one obligation.
- Add missing payments and adjust amounts or dates for confirmed matches. Flag uncertain overlaps. Equal amounts alone cannot establish a match.
- When payment dates change, reconcile installments to each contract term’s fee, including renewals. Check service coverage separately and recognize expenses on the model’s accounting basis.
- If uncertain terms change funding advice, confirm them or quantify each plausible interpretation. When a scenario shifts payments, compare cumulative payments, debt draws and cash each period with the original scenario.
- For cash cycles, match each balance to the corresponding flow for the same segment and period. Calculate consolidated ratios from totals. For a weighted average of segment cycles, use the requested weights or default to sales shares and label the basis.
- Trace supplier payments to invoices, terms and cash movements. Ratios expressed in days cannot establish receipt, due or payment dates.
- Check bank postings against opening cash. Forecast only the portion of each payment still to leave the account. Flag uncertain settlement instead of assuming a first-day debit.
- An open invoice or bill balance is as of its source's last sync. For a later close, bring it forward with the invoices, bills, credits and payments since then, or keep it out of confirmed cash and say so.
- Keep scheduled payment dates or windows. For payments in transit, use the expected bank debit date. Label estimates, including due dates used when no payment schedule exists.

## Budget versus actuals

- Align plan and actuals over the latest complete shared period using existing mappings (`Variance = Actual - Plan`). Use the requested or template variance-% convention, or `Variance / abs(Plan)` when unspecified and Plan != `0`.
- Built-in variance percentages divide the difference by the absolute value of the baseline. Check the subtraction order for scenario comparisons. For example, actual −80 versus plan −100 gives `(-80 - (-100)) / ABS(-100) = 20%` when subtracting plan from actual.
- On Budget vs. Actuals comparisons, the budget's lines are the frame. Map each actual line the budget covers to a budget line, and rebuild each subtotal on the budget's composition before taking a variance. Where the budget has a residual line such as other costs, actual lines of that kind that it does not itemise belong there.
- Reconcile each side to its own source total so every account counts once. When the budget stops at a subtotal such as operating profit, compare down to that subtotal and name the actual lines below it that the comparison leaves out.
