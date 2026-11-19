---
name: review-to-guardrails
description: Turn verified review findings into reliable checks. Use when deciding which review corrections or repeated agent mistakes to prevent with types, lint, tests, or guidance.
---

# Review to Guardrails

Find the smallest change that prevents a real mistake or saves reviewers from catching it again.

## Verify the finding

1. Read the original diff, the correction, and the checks in place. Explain what broke, who it affected, and why the checks missed it.
2. Count each incident once, even when several reviewers report it. Check for independent recurrences. A single serious failure can justify prevention. Label plausible risks and preferences separately from demonstrated failures.

## Recommend a guardrail

1. Check what the repository already has, including types, APIs, lint rules, hooks, and test harnesses. Look for the narrowest way to prevent or detect the failure.
2. Use a disposable probe when practical to test the original mistake and a valid case. Check current code for false positives, then weigh maintenance and exceptions against the benefit.
3. Lead with the best option, or say the existing checks are enough. Name the mistake it catches, where the check runs, and what it costs to maintain. Mention higher-effort options when their benefit justifies the cost.

A focused regression test may be enough. Generalize a rule when the evidence supports it across the proposed scope. Keep judgment calls as review guidance.

Read the [worked examples](references/examples.md) when deciding between lint and a regression test.

## Implement when authorized

Apply the agreed change. Verify that it catches the bad case, accepts the valid case, and gives a clear failure message. For commit hooks, test the staged content with a different version in the working copy. Report what changed, what passed, and which ideas remain proposals.

## Inspiration

Lauren Tan discusses turning review corrections into durable checks at 9:10 and reusing verification tools at 10:42. [All code is slop, except mine](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
