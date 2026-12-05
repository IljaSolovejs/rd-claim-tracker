# R&D Claim Tracker

An Excel prototype that captures R&D project data for a fictional company, calculates estimated qualifying spend and an illustrative R&D tax credit, and flags common data problems before a claim is prepared.

> **Disclaimer:** Kestrel Robotics Ltd and all figures are fictional. The calculation uses simplified rules and is an illustrative estimate, not tax advice.

## The problem
R&D tax credit claims depend on accurate staff time records and correct cost allocation across projects. In practice, this data is often scattered across spreadsheets and contains errors, such as staff allocated over 100% of their time, which makes claims slow to prepare and hard to check.

## What it does
- **Data capture:** structured tables for projects, staff, time allocations and costs
- **Validation:** flags staff whose time across projects exceeds 100%
- **Cost categories:** staff, materials, subcontractor and equipment costs kept separate
- **Eligibility:** non-R&D projects are excluded from qualifying spend
- **Configurable rate:** the credit rate is a single input on the Settings sheet (set to 35%, the rate under Finance Act 2025, per Revenue eBrief 085/26)
- **Dashboard:** key figures, a pivot table and charts by project and cost type

## How it works
| Sheet | Purpose |
|---|---|
| Dashboard | Headline figures and charts |
| Summary | Qualifying spend and estimated credit per project |
| Settings | Credit rate (named `CreditRate`), cost type rules and assumptions |
| Projects | Project list with an R&D yes/no flag |
| Staff | Annual cost per person, total time and a 100% check |
| Time | Share of each person's time per project |
| Costs | Materials, subcontractor and equipment costs per project |
| Pivot | Costs by project and cost type |

Key formulas:
- Staff cost: `=XLOOKUP([@Staff], Staff[Name], Staff[AnnualCost]) * [@Percent]`
- Spend per category: `=SUMIFS(Costs[Amount], Costs[Project], [@Project], Costs[CostType], "Materials")`
- Qualifying total: `=IF([@IsRnD]="Yes", [@Staff]+[@Materials]+[@Subcontractor], 0)`
- Estimated credit: `=[@QualifyingTotal]*CreditRate`
- 100% check: `=IF([@TotalTime]>1, "Over 100%", "OK")`

## Screenshots
### Dashboard
![Dashboard](screenshots/dashboard.png)

### Summary
![Summary](screenshots/summary.png)

### Settings and assumptions
![Settings](screenshots/settings.png)

### Staff time check
![Staff check](screenshots/staff-check.png)

### Pivot table
![Pivot table](screenshots/pivot.png)

## Claim process (BPMN)
![Claim process](process/claim-process.svg)

The process loops back to data collection whenever data is incomplete or a person's time exceeds 100%. The same checks are built into the workbook.

## Assumptions and limitations
- Time is recorded as a yearly percentage per project, not monthly.
- Equipment is shown separately and excluded from the total, as it is typically handled through capital allowances.
- The subcontractor cap and other detailed eligibility rules are not modelled.

## Next steps
- Monthly time entries
- A web version (Django) with user roles and an audit trail
- Import of timesheets from existing systems
