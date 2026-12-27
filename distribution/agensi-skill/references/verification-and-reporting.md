# Verification and reporting

## Verification ladder

1. Static review: inspect changed code, call sites, formatting, and obvious type/contract issues.
2. Focused checks: run the smallest relevant test, type checker, linter, or compiler command already configured by the project.
3. Regression checks: run related suites and integration tests when practical.
4. Diff review: inspect git diff and git status; confirm no secrets, generated artifacts, unrelated edits, or accidental deletions were introduced.

Get approval before installing dependencies, using network resources, running migrations, deleting files, or executing commands with material side effects.

## Final response template

### Result
One or two sentences describing what changed and why.

### Files changed
- path/to/file — purpose of the change.

### Verification
- command — passed/failed/not run, with concise output context.

### Remaining risks
List unverified assumptions, unavailable tools, environment limitations, and recommended follow-up. Write “None identified” only when the review supports that conclusion.

Never fabricate test output, benchmark scores, reward values, or successful execution.
