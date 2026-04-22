# AsciiDoc Leveloffset Checker - Agent Memory

## Script Usage
- Script path: `/home/shdeshpa/Documents/claude-experiments/Agent-to-check-for-level-offset-leaks/check-leveloffset-leaks.sh`
- Requires flag-based invocation, NOT a raw URL. Use `--pr <number>` for PRs.
- Available modes: `--pr <number>`, `--assembly <path>`, `--module <path>`, `--scan-all`
- The script performs both **static analysis** (per-module pattern checks) and **dynamic analysis** (heading-level validation in assemblies).

## Common Vulnerability Patterns
- **Definition list in list continuation context**: Modules ending with a definition list item followed by list continuation (`+`) are vulnerable if no `// end of module` comment is present. This can leak formatting into subsequent includes.
- See `patterns.md` for detailed notes.

## Repository: openshift/openshift-docs
- OADP docs live under `backup_and_restore/application_backup_and_restore/`
- Modules are in `modules/` directory at repo root
- Assemblies reference modules via `include::` with `:leveloffset: +1` / `:leveloffset: -1`
