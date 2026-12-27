# CodeFix Arena — Full Engine Edition

This directory documents the separate full-engine distribution track. The original application remains in the repository root; this marketplace-compatible skill package intentionally does not copy or execute it.

## Engine components

The current repository engine includes the OpenEnv-style environment loop, workspace manager, task definitions, grader, runtime debugger, API/UI layer, and inference baseline.

## Compatibility work required before commercial distribution

- Define a supported Python version and dependency lock/install path.
- Document Java JDK requirements and supported platforms.
- Replace or tightly constrain shell command execution before exposing the engine to untrusted users. The current workspace runner uses subprocess.run with shell=True; path containment alone does not sandbox command execution.
- Run workloads in an isolated, resource-limited container or equivalent sandbox. Do not treat a temporary directory as a security boundary.
- Add explicit cleanup and lifecycle handling for workspaces.
- Add tests for path traversal, symlink handling, timeouts, oversized output, process termination, and concurrent sessions.
- Audit dependency licences, task fixtures, third-party content, contributors, and the intended licence before redistributing.
- Add installation, configuration, security, and support documentation.

## Distribution boundary

The full engine should be distributed separately from the Agensi text-only skill, using a channel that supports executable software and the licence terms you choose. No proprietary or open-source licence is asserted by this documentation.
