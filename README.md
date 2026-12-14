<p align="center"><img src="assets/pd-banner.svg" width="100%" alt="Process Decomposition to Atomic Task™, an EvolvIQ method for AI and RPA business analysts by Damilola M. Obembe"></p>

<p align="center"><b>A method for business analysts on AI and RPA automation projects</b><br>
by <a href="https://github.com/DamilolaMObembe">Damilola M. Obembe</a> · Process Automation Architect · Founder of EvolvIQ<br>
<sub>Training business analysts for AI automation projects</sub></p>

---

## Why this exists

Most automation projects move straight from business requirements and high-level process maps into development. **That is the failure point.**

A process map describes what a human does. It does not define what a robot must execute. A robot cannot interpret instructions such as *"validate the claim"* or *"resolve the exception"*. It needs the process decomposed into **atomic tasks**. Until business requirements are translated to that level, they are not executable requirements.

This repository documents how to get there.

---

## The method in one line

> **Decompose first. Choose the method second. Trace the outcome end to end.**

1. **Qualify the process** before any tool is chosen. Start with the free [Automation Opportunity Scorecard](https://damilolamobembe.notion.site/42aa76efa8758131ace9e7b765ab2a7f).
2. **Work through six layers**, in order: process mapping, requirements, business rules, exception rules, automation design and atomic tasks. → [docs/03-six-layers.md](docs/03-six-layers.md)
3. **Declare a ladder** (Version 1 or Version 2) and decompose down it until every item is an atomic task. → [docs/01-the-ladder.md](docs/01-the-ladder.md)
4. **Test every task for atomicity.** → [docs/02-the-atomicity-test.md](docs/02-the-atomicity-test.md)
5. **Choose the execution method per task**: rule engine, API, RPA, AI or a human. → [docs/04-execution-methods.md](docs/04-execution-methods.md)
6. **Trace every atomic task** back to its business rule, exception rule, requirement and test case.

---

## The ladder: adapt the ladder, never the atom

| | Ladder | Use it when |
|---|---|---|
| **Version 1** (reference) | Process › Stage › Activity › Atomic Task | The process has major phases, each with its own entry and exit point, such as intake, validation, exceptions and handoff |
| **Version 2** | Process › Activity › Task › Atomic Task | The process has no distinct phases |

Organizations name and number their levels differently. That is fine. Each project declares one ladder, every item states its level and its parent, and the bottom level is always an atomic task that passes the atomicity test.

---

## What makes a task atomic

A good atomic task has **one input, one output, one execution method, and a test that proves it works.** It is traceable to the rules and requirements it serves.

Automation is qualified at the atomic-task level, not at the process level.

---

## Worked example: "Validate Member"

One step from a healthcare claims process, decomposed further into atomic tasks, each with its own execution method. Synthetic example; no real member data.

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

Notice that one "step" needs six different execution methods. Treating it as a single automation would put the wrong method on most of the work. → [examples/validate-member](examples/validate-member)

---

## Free resources

| Resource | What it gives you |
|---|---|
| **Flagship Guide: Process Automation Implementation** (PDF) | The six layers in full, a claims process walked end to end, and a complete traceability matrix |
| **Automation Opportunity Scorecard** (Excel) | Five qualification gates, effort and value scoring, a quadrant verdict and payback |
| **Practitioner Guide** (12-page PDF) | Every gate, weight and calculation in the scorecard explained |

**Download all three free:** [damilolamobembe.notion.site](https://damilolamobembe.notion.site/42aa76efa8758131ace9e7b765ab2a7f)

---

## Learn more

- ▶️ **YouTube:** [Why automation needs atomic tasks (1 minute)](https://youtube.com/shorts/5XyiANwD558) · [@DamilolaMObembe](https://www.youtube.com/@DamilolaMObembe)
- ✍️ **Substack:** [Practical lessons for business analysts moving into AI automation](https://damilolamobembe.substack.com/about)
- 🌐 **Website:** [damilolamobembe.github.io](https://damilolamobembe.github.io)
- 💼 **LinkedIn:** [Damilola M. Obembe](https://www.linkedin.com/in/damilola-m-obembe/)
- 📧 **Training and workshops:** contact@damilolamobembe.com

---

<p align="center"><sub>© 2026 Damilola M. Obembe · EvolvIQ · Automation Made Human™<br>
Process Decomposition to Atomic Task™ is a method of EvolvIQ. You are welcome to read, learn from and reference this material with attribution. All rights reserved.</sub></p>
