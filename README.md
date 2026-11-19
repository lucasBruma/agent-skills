# Agent Skills

Reusable workflows for stress-testing plans, applying specialist methods, and acting on code review.

## Skills

| Skill | When to use it |
| --- | --- |
| [grill-pragmatic](skills/grill-pragmatic/SKILL.md) | Stress-test a design against real constraints and settle decisions in rounds. |
| [professional-depth](skills/professional-depth/SKILL.md) | Apply a specialist's methods and validate the work with evidence. |
| [repo-conventions](skills/repo-conventions/SKILL.md) | Find how a repository handles similar changes and follow the pattern that fits. |
| [review-to-guardrails](skills/review-to-guardrails/SKILL.md) | Decide whether a type, lint rule, or regression test can prevent a mistake from recurring. |
| [verify-ai-pr-comments](skills/verify-ai-pr-comments/SKILL.md) | Check AI review findings on a PR, fix confirmed bugs, and explain each outcome. |

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) from your project.

```sh
npx skills add lucasBruma/agent-skills --list
npx skills add lucasBruma/agent-skills --skill review-to-guardrails -a codex -a claude-code
```

## Try it

> Use $repo-conventions for this change. Find an equivalent flow and its tests before editing, then explain any necessary deviation.

> Use $verify-ai-pr-comments on this PR. Verify each distinct finding, fix confirmed bugs, and report the evidence for each outcome.

> Use $review-to-guardrails on the last three fixes from code review. Inspect the diffs and existing checks. Recommend the smallest guardrail that would have caught a real bug.

The [worked examples](skills/review-to-guardrails/references/examples.md) show when a lint rule earns its cost and when a regression test is enough.

The catalog format was inspired by [GMaiolo/skills](https://github.com/GMaiolo/skills).
