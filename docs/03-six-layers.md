# 03 · The six layers

Every automation decision rests on six layers. Skip one, and the automation inherits the gap: unclear rules become wrong decisions, and undocumented exceptions become broken workflows. Work through the layers in order, and the right execution method for each task becomes obvious.

| # | Layer | Purpose | Key activities | Output |
|---|---|---|---|---|
| 1 | **Process Mapping** | Understand the end-to-end process | Define scope, boundaries and stakeholders · Map the As-Is and To-Be · Identify decision points and handoffs | As-Is and To-Be process maps |
| 2 | **Requirements Definition** | Capture what the process must achieve | Business objectives and success criteria · Functional and non-functional requirements · Data, compliance and policy requirements | Requirements catalogue |
| 3 | **Business Rules** | Define the standard logic | Validation and calculation rules · Data-matching and eligibility rules · Routing rules for everyday scenarios | Business Rules Matrix |
| 4 | **Exception Rules** | Handle the non-standard scenarios | Identify every exception and its trigger · Set escalation paths and review criteria · Document how each one is resolved | Exception Rules Matrix |
| 5 | **Automation Design** | Select the execution method per task | Rule engine, API, RPA, AI or human · Integrations and human-review steps · Orchestration and error handling | Execution-path design |
| 6 | **Atomic Tasks** | The smallest executable unit of work | One clear input and one clear output · One execution method, testable on its own · Traceable to rules and requirements | Atomic-task register |

## The test before layer 5

> Walk the whole process without naming a system. Only then decide what to automate.

## End-to-end traceability

Every atomic task traces back to the work it serves:

**Process › Requirement › Business rule › Exception rule › Execution method › Test case**

The full worked version, a claims process walked through all six layers with a complete traceability matrix, is in the free **Flagship Guide**: [damilolamobembe.notion.site](https://damilolamobembe.notion.site/42aa76efa8758131ace9e7b765ab2a7f).
