# From review to prevention

## Catch internal package imports with lint

In this fictional example, two changes import `@example/catalog/src/format` directly. The monorepo build resolves the path, but consumers of the published package cannot use it because the export is missing.

Extend the existing ESLint restrictions for consumer packages to flag imports from `@example/catalog/src/`. Verify that the original import fails and the public import from `@example/catalog` passes. Check existing callers for matches before enforcing the rule.

## Test a database filter at the query boundary

In a fictional warehouse app, a mock returns products from the requested supplier regardless of the query. The test can pass even if the endpoint returns products from another supplier.

Extend the integration suite to save products from two suppliers, request one supplier, and check the returned products. Keep the check in that suite. A general rule against database mocks would also catch useful tests of unrelated behavior.
