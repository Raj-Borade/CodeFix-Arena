# CodeFix Arena — Agent Skill

A text-only coding-agent workflow for structured software repair.

## What it does

- Diagnoses bugs in existing Python and Java projects.
- Guides behavior-preserving refactoring.
- Coordinates multi-file changes and verification.

## Package contents

- SKILL.md — required skill metadata and main workflow.
- references/ — language-specific and cross-file repair guidance.
- examples/ — illustrative task briefs, not executable tests.

## Compatibility

The skill delegates repository access, editing, and command execution to the host agent. The host agent must be able to inspect files and edit files; terminal access is needed for execution-based verification. It does not require a separate inference server or API key.

This package does not include the CodeFix Arena benchmark tasks, reward grader, server, Docker runtime, or automated scoring loop. Do not represent its ordinary use as a scored benchmark run.

## Packaging for submission

Create a ZIP containing exactly one top-level folder named `codefix-arena/`. Put `SKILL.md`, `README.md`, `references/`, and `examples/` directly inside that folder. Do not add a second nested copy of the folder or include the repository's `distribution/` parent.

Keep the package text-only and within Agensi's current file-count and size limits. Do not add executable binaries, secrets, external download instructions, or off-platform links.

## Before publishing

1. Confirm the marketplace's current frontmatter and upload requirements.
2. Test the workflow manually in each coding agent you intend to support.
3. Review the listing claims so every advertised capability is actually present.
4. Resolve the project's licensing intent before adding or asserting a licence.
