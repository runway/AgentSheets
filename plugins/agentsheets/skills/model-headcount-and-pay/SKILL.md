---
name: model-headcount-and-pay
description: Use when a model has employees, hires, departures, headcount, payroll or a hiring plan.
---

# Model headcount and pay

`[[build-model]]` covers formulas and tables.

## Scope

- A headcount or payroll model is one piece: a current roster with pay, plus monthly headcount and prorated payroll driven by each record's start and end dates. Build all of it unless the user narrows the request.
- For specific roles, check which hires the forecast already includes and keep the requested scope.
- Size a hiring plan against monthly staffing and annual headcount assumptions for the company and relevant departments. Label department counts based on assumed shares as estimates.
- For a company-wide plan, reconcile opening headcount plus hires minus departures to month-end headcount. Show replacement hires separately from net growth, even when headcount stays flat.

## Staffing and pay

- Timeless rosters (`Employment ID` rows, no `Date`) show `last(...)` current state. Monthly staffing (`Date` columns) tracks each employee’s jobs separately on `[`Employment ID` in any]` and sums active positions on `[]`.
- Key monthly staffing by employment record or cohort. Use `Active Positions` (`1` per active job or the active cohort count, else `0`) for prorated monthly pay:

```formula
if(`Start Date` <> null and startofmonth(`Start Date`) <= Date.Month and (`End Date` = null or startofmonth(`End Date`) >= Date.Month), `Active Positions` * (`Annual Pay` / 12) * (datedif(if(`Start Date` > Date.Month, `Start Date`, Date.Month), if(`End Date` <> null and `End Date` < eomonth(Date.Month, 0), `End Date`, eomonth(Date.Month, 0)), "D") + 1) / daysin(Date.Month, "month"), 0)
```

- For monthly `Headcount`, assign `1` per `Employee ID` with any active job, else `0`, then sum across people.
- Prorate pay for everyone active during the month, including midmonth departures.
- For changing departments, avoid `$` in `Actuals` or read dated `Department in Force`:

```formula
sum(`Active Positions`$[`Employment ID` where `Department in Force`$[`Employment ID` = `Employment ID`, Date.Month = this.Date.Month] = this.Department, Date.Month = this.Date.Month])
```

- When one employee holds multiple jobs, match each to payroll by employment ID or employer and effective dates. Preserve approved splits and source priority. For ambiguous matches or unexplained reuse, show the records and amounts and leave the affected allocation unchanged until the user confirms it.
- Estimate pay with role-level rates (person-level only from sourced or user facts, disclose estimates). Include taxes and benefits, and keep contractors, unpaid founders (`0`), uncategorized departments, and currencies explicit.

## Check before reporting

- Before confirming staffing totals, compare each saved table block’s visible employees and roles with eligible jobs for that period. Include second jobs and approved splits within the requested item filters.
- Gate payroll comparisons at close on independent coverage checks per employer and period. Match expected and posted records both ways at the available detail. Distinguish confirmed zero pay and approved exclusions from missing records.
- Before reporting payroll, flag any planned hire matching a roster or payroll record by name or role + start month. Open the reply with that pair and each monthly pay, state totals after, and keep both until the user decides.
