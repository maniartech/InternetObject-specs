---
status: candidate
description: How a stream resolves definitions atomically, selects schemas, and applies precedence with preloaded state.
---

# Schema & State

A stream carries state: header definitions, a default schema context, and the schema each
section name is bound to. This page specifies how that state is established, how it is
selected per record, and how it composes with definitions supplied before the stream begins.
All of the *semantics* — what a definition means, how a schema resolves, how `default`,
optional, `null`, and `choices` behave — belong to core; streaming only governs *when* state is
resolved and *which* schema applies. See [Definitions](../the-definitions/definitions.md) and
[Schema References](../the-definitions/schema-references.md).

## The header is resolved atomically

The header is the definitions block before the first `---`. Definition references inside it are
**position-independent**: a definition at any position may reference another regardless of
order. Because of this:

> **The header MUST be buffered and resolved as a single atomic frame before any data record is
> processed.** The header MUST NOT be resolved piecemeal. A reader buffers from the start of the
> stream up to the terminating `---`, resolves the whole block at once, and only then begins
> emitting records.

A definition that fails to resolve does not stop the stream. It is reported on the first item of
the stream ([Header faults](stream-items.md#header-faults)) and treated as undefined; the rest of the
header still applies.

Definitions are **header-only** in v1. After the first logical data record begins, the header
phase is over. There is no normative midstream definition-mutation syntax — a stream cannot add
or change definitions once data has started.

## Selecting a schema per record

A record is validated under exactly one schema context: the schema its section's name is
**bound** to. Headers resolve and bind names exactly as in a document
([Repeating a section](../the-structure/introduction/data.md#repeating-a-section)):

- `--- $Name` and `--- name: $Name` name the schema `$Name`.
- `--- name` names no schema: it uses the schema `name` is already bound to, or the default schema
  context if `name` has not appeared before.
- A bare `---` is the section `data` with the **default schema context**. It never inherits a
  binding. If no default schema exists, it selects the schemaless default context rather than
  inventing a stream-only schema.
- The first header to carry a name binds it, for the whole stream. A producer may interleave
  sections of several names in any order, and records of the same name continue one another.
- Schemas are compared by reference name, which a reader can decide from the header line alone,
  as each header arrives.

A header that uses a bound name with a **different** schema is a `mismatched-section-schema` fault.
It is **recoverable**, as in a document, and the stream continues:

- The reader **MUST** keep validating the section's records against the name's **first-bound**
  schema. The faulting header does not switch the schema.
- The fault occurs on a header, and a stream emits items only for records. The reader **MUST**
  therefore report it in the optional `headerError` field of the **first item** after the
  faulting header ([Header faults](stream-items.md#header-faults)). That record is still validated
  against the first-bound schema and, if valid, is delivered with its value. Later records of the
  section are emitted normally.

<!-- io:test skip -->
```ruby
~ $order: { id: int, status: string }
~ $user: { name: string }
--- orders: $order
~ 1001, paid
--- orders: $user         # mismatch: "orders" is bound to $order
~ 1002, pending           # record item with its value, plus headerError: mismatched-section-schema
~ 1003, paid              # record item, validated against $order
```

The `schemaName` reported on a stream item reflects the **explicit** selector declared for that
record's section, and when present MUST include the leading `$` sigil:

- If an explicit selector applied (for example `$User`), `schemaName` is that name.
- If the schema was inherited through a bound section name (`--- users` after
  `--- users: $User`), `schemaName` is the bound schema (`$User`).
- After a `mismatched-section-schema` fault, `schemaName` follows the **bound** schema the records
  are validated against, not the one the faulting header names: it is that schema's name, or
  absent if the name is bound to the default schema context.
- If the record was validated only through the active default schema context with no explicit
  selector, `schemaName` MUST be **absent**. An implementation MUST NOT synthesize a name (such
  as `$schema`) merely because a default schema was active.

A section header changes the schema context; it does not by itself produce a stream item.

```ruby
~ $User: { name: string }
~ $Order: { id: int }
--- $User
~ Alice
--- $Order
~ 1001
```

Here the reader emits two record items: the first reports `schemaName` `$User`, the second
reports `$Order`. The two `---` control frames are applied but never emitted as items.

## Unknown schema switches are recoverable

A producer MUST NOT select a schema that is not defined. A reader that meets one reports
`undefined-schema` (category `validation`) and **continues** — a data fault never stops a stream
([Streaming Error Model](error-model.md#data-faults-never-stop-a-stream)). What happens to the
records depends on whether the name is already bound:

- **The name is already bound.** The records keep the name's first-bound schema, exactly as after
  a mismatch, and the error is carried in `headerError` on the first item after the header.
- **The name is new.** There is no schema to validate against, so each record under that header
  is a record-error item carrying `undefined-schema`. No unvalidated value is delivered. The name
  stays unbound, and the next readable header starts afresh.

<!-- io:test skip -->
```ruby
~ $order: { id: int, status: string }
--- orders: $order
~ 1001, paid              # record item
--- orders: $Missing      # undefined-schema; "orders" is bound to $order
~ 1002, pending           # record item, validated against $order, plus headerError: undefined-schema
--- $Missing              # undefined-schema; "Missing" is a new name
~ 1003, paid              # record-error item: undefined-schema
--- orders
~ 1004, paid              # record item
```

When a header is both undefined and a mismatch, as `--- orders: $Missing` is above, only
`undefined-schema` is reported: one header produces one error.

## Preloaded definitions and precedence

A reader MAY be constructed with preloaded definitions and an optional fallback default schema
context **before any stream bytes are read**. This is how out-of-band schemas — agreed once
between a publisher and a subscriber — are supplied to the reader. If none are provided, the
initial definitions state is empty.

Precedence MUST match core's external-definitions behavior:

- In-stream header definitions **override** matching preloaded keys.
- An in-stream `$schema` **overrides** the fallback default schema context.
- If the stream defines no `$schema`, the fallback default schema context **remains active**.

This is what makes the shared, out-of-band deployment mode work: the wire can carry only data
sections (or a header with metadata but no schema), while the reader validates against the
schema it already holds. For the two deployment modes — embedded versus shared — see
[Schema-First Design](../core-concepts/schema-first.md).

## State reuse

Header-defined definitions become shared stream state and apply to later records. A reader MUST
reuse accepted definitions and resolved schema objects across records: an unchanged schema
context MUST NOT trigger repeated schema compilation. All definition lookup, schema resolution,
default handling, and member validation MUST be delegated to core — a reader MUST NOT embed its
own copy of the rules for `default`, optional, `null`, `choices`, or extensible-schema handling.

## See Also

- [Definitions](../the-definitions/definitions.md) — the header definition block streaming resolves atomically
- [Schema References](../the-definitions/schema-references.md) — how `$name` references resolve
- [Schema-First Design](../core-concepts/schema-first.md) — embedded versus shared (out-of-band) schemas
- [Streaming Error Model](error-model.md) — why data faults never stop a stream
