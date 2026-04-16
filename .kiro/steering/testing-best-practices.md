---
title: Testing Best Practices
inclusion: always
---

# Testing Best Practices

## Test Execution
- Always run tests with minimal verbosity to prevent session timeouts
- Use `--silent` or `--quiet` flags when available
- Filter tests with grep/pattern matching for focused testing
- Avoid running full test suites in automated contexts unless necessary

## Common Test Commands
```bash
# Flutter - Compact reporter (preferred)
flutter test --reporter compact

# Flutter - Run a single test file
flutter test test/features/scoring/score_notifier_test.dart --reporter compact

# Flutter - Run tests matching a name pattern
flutter test --name "should calculate score" --reporter compact

# Flutter - With coverage
flutter test --coverage --reporter compact

# Flutter - Integration tests
flutter test integration_test/ --reporter compact

# Dart - Unit tests only (no Flutter)
dart test --reporter compact
```

## Output Management
- Use summary reporters instead of verbose output
- Capture detailed logs only when tests fail
- Use `--bail` or `--maxfail=1` to stop on first failure
- Redirect verbose output to files when needed: `npm test > test-results.log 2>&1`

## Test Organization
- Group related tests to enable selective running
- Use test tags/categories for filtering
- Keep test names descriptive but concise
- Separate unit, integration, and e2e tests

## Performance
- Run tests in parallel when possible (`--parallel`, `--maxWorkers`)
- Use test caching mechanisms
- Mock external dependencies to speed up tests
- Skip slow tests in development with appropriate flags

## CI/CD Considerations
- Use different verbosity levels for local vs CI environments
- Capture test artifacts (coverage, reports) separately from console output
- Use test result formatters that work well with CI systems
- Consider splitting large test suites across multiple jobs