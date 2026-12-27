# CodeFix Arena — Agent Skill

A text-only coding-agent skill that brings the CodeFix Arena repair workflow to agents with repository and terminal access.

## Package contents

- SKILL.md — skill metadata and main workflow.
- references/ — language-specific and cross-file repair guidance.
- examples/ — illustrative task briefs; these are examples, not executable tests.

## Compatibility model

The skill delegates repository access, editing, and command execution to the host agent. It does not require an OpenAI API key, a separate inference server, or the original CodeFix Arena runtime.

It is suitable for coding agents that can inspect files, edit files, and optionally run project commands. Exact installation and publication steps depend on the marketplace's current creator requirements.

## Important distinction

This is not the full CodeFix Arena OpenEnv environment. It does not contain the benchmark task templates, reward grader, FastAPI/Gradio server, Docker runtime, or automated scoring loop. The full engine remains a separate distribution.

## Local review checklist

Before uploading this directory as a ZIP:

1. Confirm the marketplace currently accepts the SKILL.md frontmatter used here.
2. Review all files for accuracy and branding.
3. Test the workflow manually in each target coding agent.
4. Do not add executable scripts or binaries unless the marketplace explicitly permits them.
5. Do not add a licence file until the repository's existing licensing intent and third-party notices have been reviewed.
