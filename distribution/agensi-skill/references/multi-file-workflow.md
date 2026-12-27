# Multi-file change control

Multi-file repairs need an explicit dependency map to avoid fixing one file while breaking its callers.

1. Identify the entry point, affected modules/classes, interfaces, data models, configuration, and tests.
2. Search for every caller and implementation of any symbol whose contract may change.
3. Write a short change plan listing each file and its role.
4. Make related edits as one coherent change. Keep naming, types, error handling, and formatting consistent.
5. Update tests and fixtures alongside behavior changes.
6. Review the complete diff, not only the last edited file.
7. Run relevant tests at module and integration level where available.

Do not rename or move files, change public interfaces, update lockfiles, or perform broad migrations unless required by the request. Ask before making irreversible or high-impact changes.
