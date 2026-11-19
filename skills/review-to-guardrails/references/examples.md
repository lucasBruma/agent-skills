# From review to prevention

## Catch unsafe timezone conversions with lint

Multiple reviews caught Dayjs instance conversions that could return UTC on iOS Hermes. TypeScript accepted the calls, and Node parsed the localized date strings that Hermes could reject.

An existing ESLint rule could match the two patterns from review, `dayjs(...).tz()` and `dayjs.utc(...).tz()`. The check ran on mobile source and excluded test fixtures. A scan found zero matches in current production code.

The old pre-commit hook accepted the calls. With the rule enabled, it blocked the staged versions even when the working copy contained a fix. It accepted calendar formatting and test fixtures.

## Test a database query against the database

A mocked query returned canned sessions regardless of the date filter. The endpoint could return sessions outside the requested day while the test passed.

The integration suite now saves sessions on separate dates, calls the endpoint, and checks which sessions come back. This covers the failure directly. A repository-wide lint rule for database mocks would also flag useful orchestration tests and require exceptions.
