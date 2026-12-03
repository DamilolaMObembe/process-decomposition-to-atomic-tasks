# 01 · The ladder

**Adapt the ladder; never adapt the atom.**

Every decomposition starts at the process and ends at the atomic task. What sits in between depends on the process. A project declares which ladder it uses before decomposition begins, and states why.

## Version 1 (reference ladder)

| Level | Name | Example (healthcare claims intake, synthetic) |
|---|---|---|
| L1 | Process | CI-01 Claims Intake Validation |
| L2 | Stage | 2A Intake & Registration |
| L3 | Activity | CI-102 Check Duplicate File / Batch |
| L4 | Atomic Task | Determine duplicate status |

**Use Version 1 when** the process is large enough to break into major phases, each with its own entry and exit point: for example intake, mapping, validation, exceptions and handoff. Those phases become the **Stage** level.

## Version 2

| Level | Name |
|---|---|
| L1 | Process |
| L2 | Activity |
| L3 | Task |
| L4 | Atomic Task |

**Use Version 2 when** the process has no distinct phases. A task at L3 is then **decomposed further into atomic tasks** at L4.

## Rules that do not change

1. **Each project declares one ladder**, Version 1 or Version 2, and records the reason.
2. **Every item states its level and its parent.** Nothing floats.
3. **The bottom level is always an atomic task** that passes the [atomicity test](02-the-atomicity-test.md).
4. **Organizations may rename or renumber their levels.** The ladder adapts to the organization; the definition of an atomic task does not.

## Why stopping at "task" is expensive

A business rule written for an L3 task is not enough when a robot or an AI agent executes at L4. If decomposition stops at the task level, the rules never reach the level where the work is actually executed, and the gap is found during build or testing, when it is most expensive to fix.
