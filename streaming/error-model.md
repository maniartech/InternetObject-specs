---
status: candidate
description: The streaming error model — error categories, recoverable-versus-fatal disposition, and stream-absolute positions.
---

# Streaming Error Model

Streaming preserves the core error identity of everything semantic and defines its own errors
only for the transport and lifecycle it owns. This page specifies the **categories** an error
can have, the **disposition** that decides whether iteration continues or stops, and the
positioning rules that make a streamed error indistinguishable from the non-streaming one. The
core errors themselves are defined in [Error Model](../parsing-and-errors/error-model.md);
streaming references them and does not restate them.

> **Match on category and code, never on message.** Every error carries a stable category and a
> stable string code. Message text is non-contractual and MAY be localized. Tooling MUST branch
> on the category and code, not on the human-readable message.

## Error categories

Every error carries a **category** and a stable string **code**. The category **MUST** be derived
from the originating error's **class**.

A code has exactly **one** class, and the class a code belongs to is the group it appears under in
the core [Error Model](../parsing-and-errors/error-model.md). The two never disagree: a code in the
catalogue's *Syntax errors* section is raised as a syntax error everywhere, and likewise for
validation. That is a requirement on implementations, not an observation — where the two diverge,
two conformant readers report different categories for the same input.

| Category | Raised by |
| -------- | --------- |
| `syntax` | A tokenization or parsing failure — the catalogue's *Syntax errors*. |
| `validation` | A schema validation failure — the catalogue's *Validation errors*. |
| `stream` | A transport or lifecycle failure raised by the streaming layer. Not a fact about the document; see the `stream-` namespace below. |
| `general` | **Reserved.** No core code maps here. It exists so that a reader encountering an error from outside the catalogue has somewhere to put it, rather than mislabelling it as `syntax` or `validation`. |

The `syntax`, `validation`, and `general` categories and their codes are defined by Internet
Object **core**; streaming preserves them unchanged. The `stream` category and its codes are
defined here, because transport and lifecycle are streaming's own domain.

## Disposition: recoverable versus fatal

Disposition — what happens to iteration — is distinct from category — what the error is. In v1
the two line up simply: every core error (`syntax`, `validation`, `general`) is recoverable, and
only the `stream` category is fatal.

### Recoverable record errors

A recoverable error is reported on the records it affects — usually one logical record, which is
emitted as one **record-error item** before the reader continues to the next. These carry a core
category (`syntax`, `validation`, or `general`). The rules:

- **Parse failures are boundary-based.** When parsing fails for one record and recovery
  advances to the next `~`, the next `---`, or end of stream, that record produces **one**
  record-error item, using the primary parse error for that boundary.
- **Validation may find several problems, but the item carries one.** Validation runs after a
  successful parse and MAY collect multiple errors for one record. The reader MUST still emit
  exactly **one** record-error item for that record; its public `error` is the **first**
  collected validation error in v1.
- **Core identity is preserved.** The emitted error MUST carry the same category (derived from
  the core error class) and the same code that the non-streaming path produces. Streaming MUST
  NOT remap codes, collapse the category distinction, or invent a stream-local taxonomy for core
  errors.
- **A header fault rides on the records after it.** A fault in the definitions block or in a
  section header is raised by the header, not by a record. The reader MUST report it on the
  records that follow, as [Header faults](stream-items.md#header-faults) specifies, and MUST
  continue.
- **Truncated input is a syntax error.** If the source closes cleanly while a logical record is
  incomplete — a `~` frame began but end of stream arrived before the record could be fully
  parsed — the reader MUST emit one record-error item for the incomplete record, using the core
  parse error for truncated input (category `syntax`).
- **No partial fragments.** The reader MUST NOT emit partial record fragments before or instead
  of an error.
- **Warnings are not errors.** Non-fatal core warnings MUST NOT be promoted to record-error
  items in v1.

### Data faults never stop a stream

A stream is a pipe from a producer the reader does not control — a database export, a log, another
service. One bad item must not block everything behind it. So:

> **A fault in the data MUST NOT terminate a stream.** Every fault that describes the document —
> a malformed or invalid record, an invalid definition, an unreadable section header, an
> undefined schema, a schema mismatch — is **recoverable**. The reader reports it on the records
> it affects and continues with the next record.

How each is reported:

| Fault | Reported as |
| ----- | ----------- |
| a malformed or invalid record | that record's record-error item |
| a section header whose records still have a schema — `mismatched-section-schema`, or an undefined schema on a name already bound | `headerError` on the first item after the header; the records keep the name's first-bound schema |
| a section header whose records have no schema — an undefined schema on a new name, or `invalid-section-name` | a record-error item, carrying the header's fault, for **each** record under that header |
| an invalid definition in the header block | `headerError` on the first item of the stream; the definition is treated as undefined, so a section that selects it falls under the row above |

See [Header faults](stream-items.md#header-faults) and
[Schema & State](schema-and-state.md#unknown-schema-switches-are-recoverable).

### Fatal stream errors

A fatal error terminates iteration. It is raised **only** when nothing more can be read
correctly: a source or transport failure, cancellation, or a buffer-limit overflow (after which a
record boundary can no longer be trusted). A fatal error:

- MUST terminate iteration. The platform signals this in its own idiom — an exception, a
  rejected promise, an error result — but iteration does not continue.
- MUST NOT be emitted as a record-error item.
- carries the `stream` category.

## Streaming fatal codes

The streaming layer defines exactly these fatal codes in v1, all category `stream`:

| Code | Raised when |
| ---- | ----------- |
| `stream-buffer-exceeded` | A single pending frame (one record, or the header) exceeds the implementation's buffer limit. The limit bounds one frame; crossing it means a correct record boundary can no longer be guaranteed. |
| `stream-source-error` | The underlying source or transport fails or errors. |
| `stream-aborted` | Iteration is cancelled cooperatively (for example, via an abort signal). |

These are the only fatal errors in v1. Every core error is recoverable and keeps its core category and code. A partial record at the end of the stream is the
[truncated-input](#recoverable-record-errors) record error above: the stream has simply ended.

This preserves the governing principle: streaming defines codes only for its own
transport and lifecycle domain; everything semantic stays core's.

## Stream-absolute positions

Error positions — row, column, and offset — MUST be **stream-absolute**: measured from the
start of the stream, identical to what the non-streaming parser reports for the equivalent whole
document. The reader rebases each frame's local positions onto a running stream base across
chunk and frame boundaries. It MUST NOT report record-relative positions.

This is a direct consequence of the [equivalence rule](README.md#the-equivalence-rule): an error
from a streamed record must be indistinguishable — in category, code, and position — from the
same error produced by parsing the whole document at once.

## See Also

- [Error Model](../parsing-and-errors/error-model.md) — the core error categories and codes streaming preserves
- [Error Accumulation](../parsing-and-errors/error-accumulation.md) — why validation can collect several errors per record
- [Stream Items](stream-items.md) — how a recoverable error becomes a record-error item
- [Schema & State](schema-and-state.md) — how an unknown schema switch is recovered from
