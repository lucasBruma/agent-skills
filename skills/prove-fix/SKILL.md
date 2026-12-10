---
name: prove-fix
description: Demonstrate a fix or behavior change with matched before/after evidence. Use when asked to reproduce a bug, verify the affected journey, compare a visual change, or leave a repeatable QA demonstration.
---

# Prove a fix

1. **Capture the baseline.** Identify the trigger, current behavior and expected result. Record the revision, inputs, environment and state. Reproduce the behavior with real code or the running product before editing when possible. For an existing fix, use a trustworthy earlier capture or an isolated reproduction of the previous version. Preserve the current checkout and shared data.
2. **Repeat the case after the change.** If implementation is requested, follow repository conventions and make the smallest correct change. Run the same scenario with matching preconditions against the fixed revision. Check the actual trigger, affected behavior and the few adjacent or boundary cases most likely to regress.
3. **Verify at the right layer.** For UI, exercise the running product from its actual entry point to the visible or persisted result. Inspect the final interaction and render. For backend changes, exercise the real contract or integration. For performance, match the workload and environment, repeat runs when variability matters, and record the measurements and limits.
4. **Show one labelled Before / After comparison.** Use real screenshots or a short recording for UI, matching the screen, input, viewport and state. Preserve the originals. For non-visual changes, show comparable test results, API outputs, traces or measurements. Open the comparison in the available viewer or link the artifacts if the viewer is unavailable. State any missing baseline or mismatch explicitly. Keep artifacts outside product commits and use synthetic or redacted data where appropriate.
5. **Hand back the evidence.** Summarize the result, checks actually run, gaps and how to repeat the main case. Leave task-owned runtimes available when the user needs manual QA and follow their cleanup instructions.

If PR delivery is requested, pass the evidence to `$deliver-pr` when available. Follow the user's scope for publication, deployment and production access.
