# Example task brief: Java multi-file refactor

**Request:** Refactor duplicated formatting logic shared by two Java services without changing output.

**Expected agent behavior:**
- Inspect the build configuration, related classes, and all callers.
- Map the duplicated logic and existing output contract.
- Propose the affected-file plan before editing.
- Extract or reuse the shared behavior with minimal API disruption.
- Update tests and run the relevant build/test task.
- Review the complete diff and report verified results.

This is an illustrative workflow brief, not a bundled benchmark or guaranteed test fixture.
