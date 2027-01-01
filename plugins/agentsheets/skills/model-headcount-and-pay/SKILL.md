---
name: model-headcount-and-pay
description: Use when a model has employees, hires, departures, headcount, payroll or a hiring plan.
---

# Model headcount and pay

`[[build-model]]` covers formulas and tables.

## Scope

- Build a headcount or payroll model as one piece, unless the user asks for less. It has a current roster with pay, plus monthly headcount and prorated payroll that follow the start and end dates on each employment record.
- If the user asks about specific roles, check which of those hires the forecast already includes. Do only what they asked.
- Size a hiring plan against the monthly staffing and annual headcount assumptions for the company and the departments involved. If you split headcount by assumed shares, tell the user those department counts are estimates.
- For a company-wide plan, check that opening headcount plus hires minus departures equals month-end headcount. Show replacement hires separately from growth, even when headcount stays flat.

## Staffing

- A roster with no dates has `Employment ID` rows and shows the current state with `last(...)`.
- Monthly staffing has `Date` columns. Track each of an employee's jobs separately on `[`Employment ID` in any]`, and add up active positions on `[]`.
- Give monthly staffing one row per employment record or per cohort. `Active Positions` is `1` for an active job, or the number of active people in a cohort. Otherwise it's `0`.
- For monthly `Headcount`, give each `Employee ID` a `1` if any of their jobs is active, or `0` if not. Then add up people.
- If people change departments, leave `$` out of the `Actuals` rule. If you need `$`, read a dated `Department in Force`:

```formula
sum(`Active Positions`$[`Employment ID` where `Department in Force`$[`Employment ID` = `Employment ID`, Date.Month = this.Date.Month] = this.Department, Date.Month = this.Date.Month])
```

## Pay

- Prorate pay for everyone who was active during the month, including people who left partway through:

```formula
if(`Start Date` <> null and startofmonth(`Start Date`) <= Date.Month and (`End Date` = null or startofmonth(`End Date`) >= Date.Month), `Active Positions` * (`Annual Pay` / 12) * (datedif(if(`Start Date` > Date.Month, `Start Date`, Date.Month), if(`End Date` <> null and `End Date` < eomonth(Date.Month, 0), `End Date`, eomonth(Date.Month, 0)), "D") + 1) / daysin(Date.Month, "month"), 0)
```

- Estimate pay by role. Use a person's own pay only when it comes from a source or the user. Tell the user which figures are estimates.
- Include taxes and benefits. Show contractors, unpaid founders (`0`), people with no department and currencies explicitly.
- If someone holds more than one job, match each job to payroll by employment ID, or by employer and effective dates. Keep approved splits and the order of sources.
- If a match is unclear, or a record is used twice with no explanation, show the user the records and amounts. Leave that allocation as it is until they confirm it.

## Before you report

- **Staffing totals:** For each period, compare the employees and roles visible in each saved table with the jobs that should count. Include second jobs and approved splits that fit the filters the user asked for.
- **Payroll at close:** Before you compare payroll, check separately that each employer's records for the period are complete. Match expected and posted records in both directions, at the finest detail you have. Missing records aren't the same as confirmed zero pay or approved exclusions.
- **Possible duplicates:** Flag any planned hire that matches a roster or payroll record by name, or by role and start month. Open your reply with the pair and each one's monthly pay, then give the totals. Keep both until the user decides.
