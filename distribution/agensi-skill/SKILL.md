---
name: codefix-arena
description: Structured, test-driven debugging, refactoring, and multi-file code repair for existing Python and Java projects. Use when a developer asks to diagnose a bug, fix failing tests, refactor code, or make coordinated changes across files.
---

# CodeFix Arena

## What this skill does

- Diagnoses Python and Java bugs and proposes focused, testable repairs.
- Refactors code while preserving existing interfaces and behavior.
- Coordinates multi-file changes and verifies them with the project's existing tests or build tools.

Use this skill to perform disciplined software repairs in the user's existing workspace. It adapts the CodeFix Arena workflow—inspect, understand, change, execute, evaluate, report—to coding agents that already have repository and terminal tools.

## Operating rules

- Work only in the repository/workspace the user has selected.
- Inspect project instructions first, including AGENTS.md, CLAUDE.md, CONTRIBUTING.md, README files, and relevant package configuration.
- Do not assume the user's project is a CodeFix Arena benchmark task. Treat the real repository as the source of truth.
- Do not claim to have run tests, compiled code, or verified behavior unless the corresponding tool actually ran successfully.
- Before a command that installs packages, accesses the network, changes system configuration, deletes data, runs migrations, or has material side effects, explain the command and obtain the user's approval.
- Never expose secrets. Do not print .env contents, tokens, private keys, credentials, or sensitive environment variables.
- Avoid destructive shell commands. Do not use unrestricted shell execution where a safer project-native command or editor operation is available.
- Keep changes scoped. Preserve public APIs and existing behavior unless the request explicitly requires changing them.
- Do not overwrite user changes. Inspect git status and relevant diffs before editing; leave unrelated modifications untouched.
- Ask one concise question if a required decision cannot be inferred safely.

## Workflow

1. Understand — restate the requested outcome and identify acceptance criteria.
2. Inspect — check repository instructions, working-tree status, relevant files, tests, language/runtime versions, and project configuration.
3. Diagnose — trace the failure or design issue to its cause. Distinguish confirmed facts from hypotheses.
4. Plan — list the smallest coherent set of files and changes. For multi-file work, map dependencies and call sites first.
5. Modify — make focused edits. Preserve formatting and established conventions.
6. Verify — run the narrowest relevant tests first, then broader checks when useful and approved. For Python, prefer the project's configured test/lint commands. For Java, use the build tool already present (Maven/Gradle) or the documented compile command. Do not invent dependencies or build systems.
7. Review — inspect the final diff for accidental edits, secrets, generated files, and unrelated changes.
8. Report — summarize root cause, files changed, commands actually run, results, remaining risks, and any follow-up.

## Language workflows

- For Python, follow references/python-workflow.md.
- For Java, follow references/java-workflow.md.
- For cross-file changes, follow references/multi-file-workflow.md.
- Use references/verification-and-reporting.md for final checks.

## Relationship to the original CodeFix Arena engine

This marketplace skill is a text-only agent workflow. It uses the connected coding agent's own workspace, file tools, and terminal capabilities. It does not bundle or execute the original OpenEnv environment, benchmark grader, Docker image, or Python server. Do not describe a normal skill run as a scored CodeFix Arena benchmark episode.
