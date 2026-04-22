# Short Description Writer - Agent Memory

## Authoritative Sources
- [Red Hat Style Guide Rules](redhat-style-guide-rules.md) -- complete rules from the supplementary style guide (#shortdesc section), verified 2026-04-10
- Reference PR: https://github.com/openshift/openshift-docs/pull/104314

## Critical Rules (Quick Reference)

### Character Limits (HARD)
- Minimum: 50 characters, Maximum: 300 characters
- Overflow goes in separate paragraph(s) after the short description

### Sentence Structure
- 2 sentences typical; 3 max
- Sentence 1: Action verb + what + why context
- Sentence 2: "This helps you to..." benefit statement

### Must-Follow Style Rules
- NEVER use "enables" -- use "helps you to" or rephrase
- NEVER start with admonitions (including Technology Preview)
- NEVER repeat the module title verbatim
- NEVER use self-referential language ("This topic covers...", "Use this procedure to...")
- NEVER use feature-focused language ("This product allows you to...")
- Use active voice, present tense, second person ("you")
- Use customer-centric language: "You can... by..." or "To..., configure..."
- Include product name in title or short description for findability
- Use backticks for CR names, field names, commands, error messages
- Avoid anthropomorphism (no "Kopia recognizes" -- use "Kopia detects")
- No bulleted lists or multiple paragraphs in the short description

### Module-Type Patterns (from PR #104314)
- PROCEDURE: Start with imperative verb (Create, Configure, Enable, Resolve, Assign, Enforce)
- CONCEPT/REFERENCE: Start with "Review" or "Use"
- ASSEMBLY: Action verb + scope overview
- TROUBLESHOOTING: "Resolve" + error/issue + "by" + approach

### Placement
- Goes on line immediately after `[role="_abstract"]` (no blank line)
- In procedures: between title and prerequisites
- Additional info in separate paragraph(s) BEFORE prerequisites (AsciiDoc)

## Key Patterns from PR #104314

### General Pattern
- Short descriptions are plain text only -- no code blocks, no source blocks, no admonitions
- Error messages and code blocks belong AFTER the short description paragraph
- Spell out abbreviations on first use: e.g., `DataProtectionApplication` (DPA) custom resource (CR)

### OADP / Restic Terminology
- "Restic" is rendered in backticks as inline code
- `DataProtectionApplication` is the CR name used in OADP configuration
- The `nodeAgent` spec field replaced `restic` in newer OADP versions
- `supplementalGroups` is the field for group IDs in nodeAgent config

### Repository Structure
- Modules can be nested under topic area directories (not always flat under `modules/`)
- Module content type declared with `:_mod-docs-content-type:` (note leading underscore)
- Context variable set in parent assembly with `:context:`

### Common Fixes When Editing Existing Content
- Original files often mix short description with error details -- separate them
- Fix missing/broken backtick issues
- Remove redundant "You can resolve this issue by..." sentences -- fold into the short description
- When original has cross-reference links, move to Additional resources section
