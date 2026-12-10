---
name: support-debug
description: Diagnose and triage a bug reported to support. Compare the report with the affected release, code, telemetry and a local reproduction. Use to assess recurrence, priority, likely ownership and the smallest corrective action.
---

# Debug a support report

Find the first point where behavior diverges from expectations. If the cause is uncertain, give the last confirmed point and the check that best separates the remaining explanations.

1. **Read the report.** Read the full report, such as an Intercom conversation or Slack thread, including relevant replies and internal notes through an authorized connector or browser. Inspect attachments when they settle a question and say which evidence you actually inspected. If access is blocked, continue with available evidence.
2. **Build the timeline.** Separate expected, reported and observed behavior. Capture the trigger, error or symptom, workaround, last known good state, platform, build, environment and time with timezone. Mark unknowns and split distinct symptoms.
3. **Correlate the affected session.** Cross-check support records and telemetry before asking the reporter for a trigger, build or update ID.
   - Resolve the app account ID from support records or an authorized identity source. Treat a chat email or name as a lead. If the match is stale or shows no activity in the incident window, check other matching accounts against the reported time, platform and device. Keep ambiguous matches unconfirmed.
   - Verify what the affected build and environment emit. Query a tight window around the incident using the verified account ID. Check the events leading up to the symptom and read release metadata from the affected client. For mobile, record the native build, the running over-the-air (OTA) update ID and whether the bundle was embedded, as available.
   - If product events are empty or incomplete, verify the identity, telemetry project and environment. Check scoped error events, sampled traces or timestamped client metadata in the support system for missing evidence. Ask the reporter only for details that these sources leave unresolved.
4. **Check for a known issue.** Search prior reports, changes and code. Match the trigger and failing step before reusing a diagnosis. Use release metadata or CI publishing logs to map the observed build or OTA ID to its published commit, then check that source for the candidate fix. Track whether the fix exists locally, is merged, has shipped and was active in the affected session.
5. **Test the next boundary.** When useful, reproduce with synthetic local data on the closest version and platform. Follow the project's QA guidance. For a record missing across systems, see the [sync checklist](references/sync.md).
6. **Triage.** Assess impact, severity, observed reach and recurrence, workaround and urgency. Apply the team's priority convention when known and explain the rationale. Use code ownership and history to identify who can investigate. Verify release evidence before attributing a regression. Recommend the smallest fix to the verified cause, confirm the release status of a known fix, or name the next check.

Keep shared systems read-only. Require explicit authorization for production database reads and use the approved read-only target, exact filters, minimal projections and strict limits. Scope access to each system separately. Document blocked evidence and finish the checks you can run. Keep customer identifiers, raw payloads and signed attachment URLs out of reusable artifacts and public output.

Keep the report concise. Lead with **finding and confidence**, then **priority and rationale**, likely **owner** or unknown, evidence and checks, fix or release status, and the proposed fix or next check. Label evidence as reported, observed, locally reproduced or inferred. Limit local conclusions to the conditions you reproduced.

For an authorized fix, follow repository conventions and use the available verification workflow. Check each distinct report’s trigger, affected journey and relevant variants. Reproduce the original behavior when possible and capture matched before/after evidence. If proposal approval was requested, get it before editing.

For requested PR delivery or follow-up, use the available PR workflow and include the verification evidence. Treat edits, ticket changes, external replies, pushes and deployments as separately scoped actions.
