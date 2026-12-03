# 04 · Choosing the execution method

**The method follows the task.** Each atomic task gets exactly one execution method. A single process step usually needs several.

| Method | Use it when | Claims example (synthetic) |
|---|---|---|
| **Rule engine** | The logic is explicit, stable and must give the same answer every time | Claim validation |
| **API integration** | The data lives in another system that exposes a reliable interface | Eligibility check |
| **RPA** | The work is structured and repetitive, and no API exists | Legacy data entry |
| **AI (LLM)** | The input is unstructured and a confidence threshold can govern the output | Document extraction |
| **Human-in-the-loop** | Confidence is low, risk is high, or policy and AI disagree | Exception handling |

## Two rules worth repeating

1. **Policy overrides the model.** Where a business rule and an AI recommendation disagree, the rule wins and the case is escalated.
2. **Below the threshold, a human decides.** AI is probabilistic. Every AI task carries a confidence threshold and an exception route to human review.

## The common failure

A request such as *"we need an AI chatbot"* sounds like one task. It is really a bundle of tasks: identity validation, intent classification, knowledge retrieval, policy evaluation, escalation and audit logging. Each one may need a different method. Mapped at the request level, the team picks one method for the whole bundle, usually an LLM, and the wrong method lands on most of the work.
