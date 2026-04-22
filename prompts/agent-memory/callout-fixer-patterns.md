# Callout Formatting Patterns (Reference PR #104314)

## Block form
```
[NOTE]
====
Text here.
====
```

## In list context: use `+` continuation, no blank lines between `+` and the callout
```
. Step text.
+
[NOTE]
====
Note text.
====
```

## Key rules
- No blank line between `+` and `[NOTE]`/`[WARNING]`/etc.
- No blank line between step text and `+` when the callout belongs to that step
- No double blank lines after closing `====`
- `+` must be on its own line
