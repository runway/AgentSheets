---
name: model-debt-and-valuation
description: Use when a model has loans, credit facilities, accrued interest, day counts, discounted cash flows or a valuation.
---

# Model debt and valuation

`[[build-model]]` covers formulas and tables, and `[[model-financial-statements]]` covers cash forecasts and statements.

## Loans and credit facilities

- Verify cash waterfall and debt sweep priority from source facts. Solve same-period average-balance revolver interest in closed form to prevent `#CIRC!`, and verify cash and revolver invariants every period.
- Roll a loan forward as opening balance plus interest plus draws less repayments.
- Where the source repays a loan only from surplus cash, no payment is due on it. Its interest stays in its balance, and neither cash nor another facility pays it. The surplus then repays balances in the order the source states.
- A revolving credit facility is the balancing line. Calculate its draw last and let it cover any shortfall in the payments above it, up to its limit. Record a payment as missed, deferred or converted only for the part the facility cannot cover.
- A minimum cash balance is a level the facility restores, at the step where the source ranks it. Payments ranked before that step draw on all cash and the unused facility. Only payments ranked after it, such as distributions, wait until cash is above the minimum.
- Measure arrears against the schedule. The amount due on a payment date is what returns the balance to its scheduled closing balance: the installment falling due plus everything unpaid before it. Use that amount wherever payments are capped, shared between claims of equal rank, or tested.
- A loan balance dropping to zero without a matching repayment or documented adjustment is a gap. Do not rely on zero forecast payments until you explain the drop.
- Reconcile each outstanding loan across `Last close` against lender statements or independent accounting records. Flag unsupported balances. Trace opening principal, draws, capitalized charges, principal repayments and adjustments into the forecast.
- Separate interest from principal in cash payments and past debits from future payment terms.

## Day counts, accruals, and discounting

- For accruals, split the timeline wherever the balance or rate changes. Measure the exposure of each balance from the contractual time elapsed at its start and end. Check a transaction inside a reporting period against an independent calculation of what had accrued by that date, and follow any explicit allocation rule.
- To measure the time in years between two dates, as when discounting a dated cash flow, use `yearfrac` with the basis of the stated day count. The Act/Act and 30/360 rules below set how interest accrues over a period; they do not replace that measure.
- For interest accrued over a period under Act/Act, divide the period's days that fall in each calendar year by the length of that year, 365 or 366. `yearfrac` with basis `1` divides a period that ends on 1 January after a leap year by 365, so count the days and the year length directly.
- Under 30/360, every month counts 30 days. When the accrual is spread over calendar days, each day accrues 1/360, a 31st day accrues nothing, and the last day of February takes the days that remain to 30.
- A business-day count follows the calendar of the instrument's market. Count its market holidays as non-business days, including those that are not legal holidays.
- In a periodic model, discount the cash flow of period n by n periods, so month n is n/12 of a year. Count days only for a stub that starts or ends inside a period, or when the source names a day count.
- When the source dates no period ends, the periods run from the valuation basis date, so forecast period n ends n periods after it.

## Valuation

- In an iterative WACC, the equity weight is the equity value the same DCF returns at the valuation date. Iterate until the two agree.
- NOPAT is EBIT times one minus the tax rate, whatever the sign of EBIT. A rule that floors income tax at zero applies to the income statement's tax line.
- In a comparables valuation, the company being valued is not one of its own peers. Leave it out of the peer statistics even when its row sits in the same table.
