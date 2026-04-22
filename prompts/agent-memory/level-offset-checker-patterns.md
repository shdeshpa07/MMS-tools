# Leveloffset Leak Patterns

## Vulnerability: Definition list ending in list continuation context
- **Seen in**: `modules/resolving-incorrect-aws-credentials-issue.adoc` (PR #106978)
- **Description**: Module ends with a definition list item that uses list continuation (`+`). Without an explicit `// end of module` comment or block terminator, the list context can leak into whatever content follows the `include::` directive in the parent assembly.
- **Fix**: Add `// end of module` comment or an explicit block terminator at the end of the module file.
- **Dynamic impact**: In PR #106978, the dynamic analysis still passed, meaning heading levels were correct despite the static vulnerability. This suggests the leak may only manifest under certain assembly arrangements.
