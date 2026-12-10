---
name: support-debug
description: Diagnose and triage a bug reported to support. Compare the report with the affected release, code, telemetry and a local reproduction. Use to assess recurrence, priority, likely ownership and the smallest corrective action.
---

# Debug a support report

Find the first point where behavior diverges from expectations. If the cause is uncertain, give the last confirmed point and the check that best separates the remaining explanations.

1. **Read the report.** Read the full report, such as an Intercom conversation or Slack thread, including relevant replies and internal notes through an authorized connector or browser. Inspect attachments when they settle a question and say which evidence you actually inspected. If access is blocked, continue with available evidence.
2. **Build the timeline.** Separate expected, reported and observed behavior. Capture the trigger, error or symptom, workaround, last known good state, platform, build, environment and time with timezone. Mark unknowns and split distinct symptoms.
3. **Check for a known issue.** Search prior reports, changes and code. Match the trigger and failing step before reusing a diagnosis. Verify whether the affected release contains a candidate fix. Track local, merged and released fixes separately.
4. **Test the next boundary.** Verify event definitions and whether the affected build should emit them before querying telemetry. For telemetry such as PostHog product events or Sentry errors, use the narrowest event, time window and identity filter. When useful, reproduce with synthetic local data on the closest version and platform. Follow the project's QA guidance. For a record missing across systems, see the [sync checklist](references/sync.md).
5. **Triage.** Assess impact, severity, observed reach and recurrence, workaround and urgency. Apply the team's priority convention when known and explain the rationale. Use code ownership and history to identify who can investigate. Verify release evidence before attributing a regression. Recommend the smallest fix to the verified cause, confirm the release status of a known fix, or name the next check.

Keep shared systems read-only. Require explicit authorization for production database reads and use the approved read-only target, exact filters, minimal projections and strict limits. Scope access to each system separately. Document blocked evidence and finish the checks you can run. Keep customer identifiers, raw payloads and signed attachment URLs out of reusable artifacts and public output.

Report the **finding and confidence**, priority and rationale, likely owner or unknown, evidence and checks, fix or release status, and the proposed fix or next check. Label evidence as reported, observed, locally reproduced or inferred. Limit local conclusions to the conditions you reproduced.

When a fix is authorized, follow repository conventions and verify the original trigger, affected journey and relevant variants before reporting success. Honor any requested review of the proposal before editing. Treat fixes, ticket changes, external replies, publication and deployment as separately scoped actions.
