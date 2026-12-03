# Worked example · Validate Member

**Process:** healthcare claims processing (synthetic example, no real member or patient data)
**Step decomposed:** *Validate Member*

The end-to-end claims process: Receive Claim › **Validate Member** › Check Coverage › Apply Rules › Adjudicate Claim › Generate Payment › Notify Member. Denied claims branch into a Denial & Appeals path, and that path must be mapped too.

"Validate Member" reads like one step on a process map. Decomposed further into atomic tasks, it becomes eight units of work with six different execution methods.

| # | Atomic task | Execution method |
|---|---|---|
| 1 | Extract member ID from the claim | RPA / data extraction |
| 2 | Validate member ID format | Rule engine |
| 3 | Check member eligibility | API call |
| 4 | Retrieve plan details | API call |
| 5 | Apply eligibility rules | Rule engine |
| 6 | Handle an ineligible member | Exception rule |
| 7 | Log the validation result | System log (automated) |
| 8 | Route to the next step or to manual review | Workflow + human |

The same table is in [atomic-tasks.csv](atomic-tasks.csv) for use in a spreadsheet.

## What to notice

- **No single tool fits the step.** RPA, rule engine, API, workflow and a human each own part of it.
- **The exception is its own task** (task 6), not a footnote.
- **The human is designed in, not added later** (task 8).

## Related exception rules (from the same process)

| Exception | Route |
|---|---|
| Missing member ID | Manual review |
| Service not covered | Escalate |
| Duplicate claim | Hold |
| High-cost claim | Supervisor review |

Full walkthrough, with the traceability matrix: the free **Flagship Guide** at [damilolamobembe.notion.site](https://damilolamobembe.notion.site/42aa76efa8758131ace9e7b765ab2a7f).
