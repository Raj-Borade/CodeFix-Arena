# Java debugging and refactoring

## Diagnose

1. Inspect project instructions, Java version, and build files such as pom.xml, build.gradle, or build.gradle.kts.
2. Trace the entry point, package declarations, imports, class relationships, and method signatures.
3. Reproduce the compile or test failure using the project's existing build tool.
4. For multi-file defects, map the call chain and data flow across all affected classes before editing.

## Repair

- Keep package names, visibility, method contracts, and dependency-injection conventions consistent.
- Update callers and tests when a method signature must change.
- Preserve behavior while refactoring; avoid unnecessary class or framework changes.
- Do not introduce a new build system or dependency merely to make a sample compile.

## Verify

- Prefer the existing Maven or Gradle wrapper when present.
- Run focused tests or the smallest relevant module task first.
- If the project is a simple source-only example with no build tool, explain the required JDK tools before running javac or java.
- Distinguish compilation success from behavioral correctness; check expected outputs and tests separately.
