# 02 · The atomicity test

An **atomic task** is the smallest executable unit of work. It cannot be broken down further.

## The test

A task is atomic when you can answer **yes** to all five:

| # | Question |
|---|---|
| 1 | Does it have **one clear input**? |
| 2 | Does it perform **one controlled action**? |
| 3 | Does it produce **one clear output**? |
| 4 | Does it have **one execution method** (rule engine, API, RPA, AI or a human)? |
| 5 | Can it be **tested on its own**, with a pass or fail result? |

And one condition that makes it usable: it is **traceable** to the business rule, exception rule and requirement it serves.

If any answer is no, the task is decomposed further.

## Human judgment does not make a task non-atomic

An atomic task can involve human judgment. When it does, that requirement lives in the **governing business rule**: who decides, against what criteria, and what happens next. The task itself still has one input, one output and one method, and that method is *human review*.

## Examples

| Not atomic | Why | Decomposed further into |
|---|---|---|
| "Validate the claim" | Many inputs, many checks, several methods | Extract member ID · Validate ID format · Check eligibility · … |
| "Resolve the exception" | No single input or output; the method depends on the exception | One atomic task per exception type, each with its own route |
| "Validate member ID format" | **Atomic.** One input (member ID), one action, one result (valid or invalid), one method (rule engine), testable | — |
