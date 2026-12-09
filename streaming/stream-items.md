---
status: candidate
description: The two-kind stream-item model the reader emits, record indexing rules, and degenerate inputs.
---

# Stream Items

A reader emits a sequence of **stream items**, in wire order. Each item corresponds to exactly
one logical data record and is exactly one of two kinds: a **record** (success) or a
**record-error** (recoverable failure). This page defines that abstract model. The concrete
representation — object shape, field names, a sum type, an iterator of results — is chosen by
each platform, but every implementation MUST preserve the model described here.

> **Two kinds, never more.** Implementations MUST NOT introduce additional item kinds in v1.
> The discriminant names the *protocol event* — record versus record-error — not the type of
> the payload. New metadata MAY be added only as optional, additive fields that do not change
> the meaning of the fields below.

## The record item

A **record item** represents one successfully parsed and validated record. It carries:

| Field | Meaning |
| ----- | ------- |
| `kind` | `record` (success). |
| `recordIndex` | The zero-based position of this record in the stream (see below). |
| `schemaName` | Present **only** when an explicit schema selector applied; otherwise absent. See [Schema & State](schema-and-state.md). |
| `value` | The complete parsed record value — identical to what the non-streaming core path produces for that record. |
| `headerError` | Optional. Present **only** on the first item after a header that raised a fault. See [Header faults](#header-faults). |

A record item MUST carry a complete record value. It MUST NOT carry a record error; the only
error it may carry is the optional `headerError`, which describes the header, not the record.

## The record-error item

A **record-error item** represents one record that failed recoverably. Iteration continues to
the next record. It carries:

| Field | Meaning |
| ----- | ------- |
| `kind` | `record-error` (recoverable failure). |
| `recordIndex` | The zero-based position of this record — counted exactly as a successful one. |
| `schemaName` | Same rule as the record item: present only when an explicit selector applied. |
| `error` | The failure, preserving the core error identity (category + code). See [Streaming Error Model](error-model.md). |
| `headerError` | Optional. Same rule as the record item. |

A record-error item MUST carry no value. An item MUST NOT carry both a value and a recoverable
record error — the two kinds are mutually exclusive. The optional `headerError` is not a record
error and does not count.

## Header faults

A header is not a record, so it has no item of its own. A fault in one — the definitions block or a
`---` section header — is never fatal ([Streaming Error Model](error-model.md#data-faults-never-stop-a-stream)).
It is reported on the records that follow it, in one of two ways, depending on whether those
records still have a schema to be validated against.

**The records still have a schema.** This is the case for `mismatched-section-schema`, for an
undefined schema on a name that is already bound, and for an invalid definition in the definitions
block (which is reported on the first item of the stream). The fault is carried in the optional
`headerError` field of the **first item** after that header, whichever kind that item is:

- If the record is valid, it is a **record** item: it carries its `value` **and** the
  `headerError`. The record is delivered, as a document would keep it.
- If the record fails on its own, it is a **record-error** item: its `error` is the record's own
  failure, and `headerError` carries the header's.

**The records have no schema.** This is the case for an undefined schema on a name not yet bound
(`--- $Missing` as the first use of `Missing`), and for a header that cannot be read at all
(`invalid-section-name`). No record under that header can be validated, so **each** of them is a
**record-error** item whose `error` is the header's fault. No unvalidated value is delivered.
`headerError` is not used, since `error` already says it. The next readable header starts afresh.

If no record follows a faulting header before the next header or the end of the stream, no item
carries the fault. No record was affected by it.

`headerError` is an additive field in the sense above: it does not change the meaning of `kind`,
`value` or `error`, and a consumer that ignores it still receives every record. It MUST preserve
the core error identity (category + code), like `error`.

## Record indexing

`recordIndex` is the stable identity of a record's position in the stream. Its rules are strict:

- It is **zero-based** and counts **logical data records** — not chunks, lines, or sections.
- It MUST increment for **both** kinds. A failed record consumes an index exactly as a
  successful one does, so indices are **dense and gap-free**.
- It is **stream-global**. It MUST NOT reset on any section header, a bare `---` included.
- Items MUST be emitted **in wire order**: the item with index *n* before the item with index
  *n+1*.

Consider a stream whose second record is malformed:

```text
---
~ { id: 1 }
~ { BROKEN
~ { id: 2 }
```

The reader emits three items in order: a `record` at index `0`, a `record-error` at index `1`,
and a `record` at index `2`. The bad record still consumes index `1`; the third record is `2`,
not `1`. The reader MUST NOT leak partial fragments of the broken record before its error item.

## Degenerate and empty inputs

The reader's behavior on trivial inputs follows directly from the framing rules and the
equivalence rule — these cases are specified so every implementation agrees:

- An **empty source** (zero bytes) MUST emit zero items and complete normally.
- A **whitespace-only or blank-line-only** source MUST emit zero items and complete normally.
- A **header-only stream** (definitions, then `---`, then end of stream with no records) MUST
  emit zero items and complete normally.
- A **trailing bare `---`** with no following records MUST NOT emit an item and MUST NOT error.
- A **bare `~`** with no payload (or `~` followed only by whitespace) is delegated to core like
  any other record. Under an active schema it yields whatever core produces — typically a
  validation failure, hence one `record-error` — and with no active schema it yields core's
  empty record. Streaming MUST NOT special-case it into a stream-only error, because that would
  diverge from the non-streaming parse of the same input.

## See Also

- [Schema & State](schema-and-state.md) — when `schemaName` is present and how selectors work
- [Streaming Error Model](error-model.md) — what a record-error item's `error` preserves
- [Wire Format & Framing](wire-format.md) — how `~` records and `---` frames are read off the wire
- [Collection](../the-collections/collection.md) — the record sequence each item maps to
