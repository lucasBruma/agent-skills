---
name: repo-conventions
description: Find and apply the conventions of the repository you are working in. Use when implementing or reviewing a change that should follow local patterns.
---

# Repo Conventions

Find how the repository solves the same problem before introducing a new pattern.

## Find a precedent

1. Read the repository instructions and the closest guide for the affected area.
2. Find an existing flow with the same responsibility. Read its entry point, implementation, and nearest tests. Match the data source, lifecycle, and failure behavior that matter to the change.
3. Follow the documented convention. When examples differ, favor the one with the closest contract and failure behavior. If no precedent fits, choose the simplest approach consistent with the repository's rules.

## Apply the pattern

- **Validation.** Find where raw input becomes trusted data. Trace every path into code that relies on that guarantee before relying on it or removing a check. Types describe the expected shape. Runtime validation establishes it for external input.
- **State and async work.** Find the owner of the state and its lifecycle. Reuse its handling of pending work, failures, and retries. Add coordination only when a requirement or reproduced failure calls for it.
- **Persistence.** Before storing a value, check whether existing data can supply or derive it. If it needs storage, identify who writes it, who reads it, and how updates keep it correct.
- **Tests.** Name the behavior that can break. Use the repository's existing harness at the boundary where the failure occurs, and assert the observable result.

## Review the diff

Trace changed data from input to output. Check that existing callers and failure paths retain their expected behavior. Run the relevant repository checks. Point to the precedent and explain any deviation with the requirement or failure that warrants it.

## Example

An HTTP route validates a quantity before calling a service. A file importer also calls that service. Check whether the importer validates each row before passing it on. If it sends raw values, validate them at the import boundary so both callers uphold the service's contract.
