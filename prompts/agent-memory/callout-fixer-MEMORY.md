# Callout Fixer Memory

## User Preferences
- "Callouts" means numbered callout annotations (`<1>`, `<2>`, etc.) in code blocks, NOT admonitions (NOTE/WARNING/etc.).
- Convert `<1>` style callouts to `where:` definition lists following reference PR #104314.
- Do NOT fix trailing whitespace, admonition blocks, backtick wrapping, or other formatting unless explicitly asked.

## Pattern: Callout to Definition List (from PR #104314)
Before:
```
----
<1> Description of field1.
<2> Description of field2.
```
After:
```
----
+
where:
+
`field1`:: Description of field1.
`field2`:: Description of field2.
```

- Remove `<1>` markers from inside code blocks
- Replace callout annotation lines with `where:` definition list
- Use `+` continuation between `----` and `where:`, and between `where:` and the definition list
- Wrap field/parameter names in backticks with `::` definition list syntax

## Definition List Descriptions
- Start descriptions with "Specifies" wherever applicable (e.g., `field`:: Specifies the ...)
- Only omit "Specifies" when it doesn't make grammatical sense (e.g., replacement instructions like "Replace `<var>` with...")

## Detailed patterns
- See [patterns.md](patterns.md)
