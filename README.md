# Agent Skills

Reusable workflows for verifying AI review findings, preventing repeat mistakes, and building changes that fit the repository.

## Skills

| Skill | When to use it |
| --- | --- |
| [review-to-guardrails](skills/review-to-guardrails/SKILL.md) | Decide whether a type, lint rule, or regression test can prevent a mistake from recurring. |
| [verify-ai-pr-comments](skills/verify-ai-pr-comments/SKILL.md) | Check AI review findings on a PR, fix confirmed bugs, and explain each outcome. |
| [grill-pragmatic](skills/grill-pragmatic/SKILL.md) | Stress-test a design against real constraints and settle decisions in rounds. |
| [professional-depth](skills/professional-depth/SKILL.md) | Apply a specialist's methods and validate the work with evidence. |
| [repo-conventions](skills/repo-conventions/SKILL.md) | Find how a repository handles similar changes and follow the pattern that fits. |
| [support-debug](skills/support-debug/SKILL.md) | Diagnose a support report, check the affected release, and recommend a priority and next action. |

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) from your project.

```sh
npx skills add lucasBruma/agent-skills --list
npx skills add lucasBruma/agent-skills --skill review-to-guardrails --skill verify-ai-pr-comments -a codex -a claude-code
```

## Examples

### Turn a review fix into a guardrail

> Use $review-to-guardrails on the last three review fixes. Check what the existing tests and lint missed. Recommend the smallest check that would catch each recurring mistake.

See when a broken package import earns a lint rule and when a database regression test is enough. [Worked examples](skills/review-to-guardrails/references/examples.md)

### Verify AI comments on a pull request

> Use $verify-ai-pr-comments on this PR. Group duplicate findings, reproduce the plausible bugs, and report the evidence for each outcome.

See how one reproduction can settle two bot comments about a broken CSV export. [Worked example](skills/verify-ai-pr-comments/references/example.md)

### Follow an existing repository pattern

> Use $repo-conventions for this change. Find an equivalent flow and its tests before editing, then explain any necessary deviation.

The catalog format was inspired by [GMaiolo/skills](https://github.com/GMaiolo/skills).
