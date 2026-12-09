---
status: candidate
description: Accumulating per-object validation errors and per-region syntax errors.
---

# Error Accumulation

Rather than stopping at the first problem, a conformant processor **accumulates** errors and
returns them together, alongside whatever data parsed successfully. This gives authors a full
picture in one pass.

## Per-object validation errors

Each record is validated independently and may contribute **zero, one, or many** errors. A
failing record is marked as an error; the others are unaffected:

```ruby
~ $schema: { name: string, age: { int, max: 25 } }
---
~ James, 20    # ✓
~ Alex, 30     # ✗ mismatched-max
~ Bob, 22      # ✓
```

The result contains two valid records and one error entry — not a single fatal failure.

## Per-region syntax errors

Syntax errors are accumulated per recovered region (between boundaries). One unparsable record
yields one error, and parsing resumes at the next `~` or `---`.

## Partial output

Because errors are accumulated rather than thrown, the loaded result includes the records that
succeeded. Consumers can render valid data and surface the error list side by side (for
example, editor markers at each error's position).

## Repeated section names

Repeating a section name is legal: a later section with the same name
[continues](../the-structure/introduction/data.md#repeating-a-section) the earlier one, and its
records are appended in document order. One fault remains:

* the name is bound to a **different schema** — `mismatched-section-schema`.

A recovering parser reports it on the faulting header and carries on. It **MUST NOT** drop the
section, **MUST NOT** let one section overwrite another, and **MUST NOT** rename it: the section's
records join the name as written and are validated against the name's **first-bound** schema. One
header produces one error.

```
--- users: $a        → users, validated against $a
--- users: $b        ✗ mismatched-section-schema; records appended to users, validated against $a
--- users: $c        ✗ mismatched-section-schema; records appended to users, validated against $a
```

The same holds for sections that carry no name of their own. They take the default name `data` and
the default schema. While `data` is bound to the default schema, bare sections continue one another.
Once `data` is bound to a different schema, **each** bare `---` faults against it, and its records
still join `data`:

```
--- data: $x         → data, validated against $x
---                  ✗ mismatched-section-schema (a bare `---` is the default schema, not $x)
---                  ✗ mismatched-section-schema again; both sections' records join data
```

The document is still invalid: a [section name has one
schema](../the-structure/introduction/data.md#rules-for-section-names-and-schemas), and the error
is reported alongside the recovered data. The fault is **structural**, not lexical, since every
character in the document is valid.

## See Also

- [Error Codes](error-codes.md) · [Error Model](error-model.md) · [Parser Behavior & Recovery](parser-behavior.md)
- [Collection Rules](../the-collections/collection-rules.md)
