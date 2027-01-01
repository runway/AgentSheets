---
name: model-debt-and-valuation
description: Use when a model has loans, credit facilities, accrued interest, day counts, discounted cash flows or a valuation.
---

# Model debt and valuation

`[[build-model]]` covers formulas and tables. `[[model-financial-statements]]` covers cash forecasts and statements.

## Loans and credit facilities

- Take the order of payments, including any debt sweep, from the source.
- Roll a loan forward as opening balance plus interest plus draws less repayments.
- A revolving credit facility covers whatever cash is missing. Calculate its draw last, and let it cover any shortfall in the payments above it, up to its limit. Record a payment as missed, deferred or converted only for the part the facility can't cover.
- If revolver interest depends on the average balance in the same period, solve it algebraically, because a direct formula would refer to itself and return `#CIRC!`. Check in every period that cash and the revolver stay within their limits.
- Keep interest and principal separate in cash payments. Keep past debits separate from future payment terms.
- Reconcile each loan outstanding at `Last close` against lender statements or independent accounting records. Flag balances nothing supports. Trace opening principal, draws, capitalized charges, repayments and adjustments into the forecast.
- If a loan balance drops to zero with no matching repayment or documented adjustment, something is missing. Don't rely on zero forecast payments until you can explain the drop.

## Day counts and accruals

- Split the timeline wherever the balance or rate changes. Measure how long each balance was outstanding from the contract dates when it started and ended.
- If a transaction falls inside a reporting period, check it against a separate calculation of what had accrued by that date. Follow any allocation rule the contract gives.
- **Act/Act:** For interest accrued over a period, divide the days in each calendar year by that year's length, 365 or 366. Count the days and the year length yourself. `yearfrac` with basis `1` divides by 365 when a period ends on 1 January after a leap year.
- **30/360:** Every month has 30 days. If you spread the accrual over calendar days, each day accrues 1/360 and a 31st accrues nothing. The last day of February takes whatever days are left to reach 30.
- **Business days:** Follow the calendar of the instrument's market. Its market holidays aren't business days, even when they aren't legal holidays.

## Discounting

- To measure the years between two dates, as when you discount a dated cash flow, use `yearfrac` with the basis of the stated day count. The Act/Act and 30/360 rules above are only for interest that accrues over a period.
- In a periodic model, discount period n's cash flow by n periods, so month n is n/12 of a year. Count days only for a partial period at the start or end, or when the source names a day count.

## Valuation

- When WACC depends on the valuation, use the equity value that the same DCF returns at the valuation date as the equity weight. Repeat until the two agree.
- In a comparables valuation, leave the company you're valuing out of the peer statistics, even if its row is in the same table.
