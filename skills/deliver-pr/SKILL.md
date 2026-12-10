---
name: deliver-pr
description: Open or update a pull request with a concise description and real evidence, then follow the checks and reviews requested for that PR. Use for PR delivery and ongoing review follow-up.
---

# Deliver a pull request

## Prepare and publish

- Confirm the target repository, branch, base and head. Review the scoped diff, preserve unrelated work and run the repository's required checks. Open or update the PR within the user's publication authorization.
- Write a concise description that leads with what changes for the user and why. Include implementation details that matter to review.
- Use matched before/after screenshots for visual changes and a short recording for interaction, navigation, animation or latency changes when useful. For non-visual changes, include the relevant reproduction, test result or observable output. Use `$prove-fix` when available to capture missing evidence. State verification gaps and remove sensitive data from artifacts.
- Put the evidence directly in the description. On GitHub, use the signed-in PR editor to attach screenshots and recordings when supported. Reload after saving and check that images render and videos play. Keep artifacts out of product commits. If attachment upload is unavailable, explain the gap and use a suitable authorized alternative. Link the PR in the current thread where supported.

## Follow reviews

- Establish which checks and reviewers the user wants followed, such as Greptile and Cursor Bugbot. Review existing findings first. Use `$verify-ai-pr-comments` when available. Otherwise verify each distinct claim against the current code, reproduce plausible findings and make minimal confirmed fixes within scope. Run relevant checks and update evidence when behavior changes. Publish fixes and reply to or resolve threads within the user's authorization.
- Request a review when the configured reviewer needs a manual trigger. For example, [Bugbot](https://cursor.com/docs/bugbot) can be triggered by an eligible user with a top-level `bugbot run` comment. Check for an existing request or review of the current head before triggering another run. Follow the user's authorization to post.
- Once immediate work is finished, use the environment's event-driven PR watcher if available. Keep it active through the requested review outcome, including after CI completes when reviews are pending. On each update, refresh the head, checks and reviews, then act on new findings before waiting again. If persistent watching is unavailable, report the current status and what still needs a check.
- For requested bot approvals, confirm each reviewer approved or reported a clean review of the latest head. After a new push, look for fresh results. Pending, stale, skipped or failed reviews leave that requirement open, even if CI is green. Stop watching once the requested outcome is met, the PR closes, the user stops the task, or a concrete blocker prevents further work. Report unresolved findings or blocked checks and avoid repeating failed triggers without new evidence.

Hand back the PR link, latest head, evidence, relevant CI and reviewer outcomes, any follow-up fixes and remaining gaps. Merge only when separately requested.
