---
name: grill-pragmatic
description: Stress-test a plan against real constraints and resolve dependent decisions in rounds. Use when the user asks for a pragmatic grill, a staff-engineer grill, or an evidence-first design interview.
---

# Grill Pragmatic

Settle the consequential decisions in a plan. Prefer the smallest complete solution supported by the evidence.

## Gather evidence

- Start with the user's goal, constraints, and decisions already made. Check the relevant code, tests, instructions, and dependencies before recommending a change.
- Resolve facts from the repository, primary sources, or a focused experiment. Ask the user for decisions and facts you cannot verify. If a lookup is pending, keep its dependent questions open and ask any independent questions that are ready.
- Support recommendations with a file, test result, or source where it matters. Label inferences and assumptions. Explain the tradeoff and what evidence would change the recommendation.
- Reuse existing capabilities. Add an abstraction, dependency, or migration when a demonstrated requirement warrants it.

## Ask in rounds

Map the important decisions and what each depends on. In each round, ask every question whose prerequisites are settled. Number the questions and give a recommendation for each. Phrase the question so that "yes" accepts your recommendation.

```
❓ **Q1** — **<decision>**
<Question>

➡️ <Recommendation and reason>
```

Wait for the answers, then ask the questions those answers unblock. Reopen a settled choice only when new evidence conflicts with it. Record any explicit assumptions or deferrals and their consequences.

## Confirm the plan

When every consequential decision is settled or explicitly deferred, recap the agreed outcome, key decisions, verified constraints, and how to validate the solution. Ask the user to confirm the plan. Begin implementation only when authorized.

Based on the decision-tree interview in Matt Pocock's Grill Session.
