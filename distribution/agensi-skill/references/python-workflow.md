# Python debugging and refactoring

## Diagnose

1. Read project guidance and Python configuration such as pyproject.toml, setup.cfg, tox.ini, requirements files, and test configuration.
2. Identify the entry point and the smallest failing test or reproducible command.
3. Read the relevant implementation and its callers before editing.
4. Classify the issue: syntax/import, type/contract, runtime exception, incorrect logic, data handling, concurrency, or performance.

## Repair

- Prefer a minimal fix that addresses the cause rather than suppressing the symptom.
- Preserve function signatures and documented behavior unless the requested change requires otherwise.
- For refactoring, identify duplicated behavior and shared invariants before extracting helpers.
- Avoid broad exception handling, silent fallbacks, and unrelated formatting churn.
- Add or update focused tests for the reported behavior when the project has a test framework.

## Verify

- Use the project's existing environment and documented commands.
- Run the narrowest relevant test first; then run the broader test suite if appropriate.
- If dependencies are missing, report that fact before proposing installation.
- Report exact commands and outcomes. Static code inspection is not equivalent to executing tests.
