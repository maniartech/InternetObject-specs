---
status: informative
description: The record of substantive changes to the specification — during the 1.0 Draft, and then for each release.
---

# Version History

This page records **substantive** changes to the **specification**, newest first: during the
1.0 Draft, one entry per publication, and from 1.0 onward, one entry per release. Implementations (such as `io-js2`) version independently under their own SemVer and declare
which specification version they conform to.

## 1.0 Draft — in progress

The specification is in its **1.0 Draft**: it is still being authored, most features are at
**Candidate** maturity, and it may change without a version bump until 1.0 is finalized.

There are **no released versions yet** — the first version entry here will be **1.0**, recorded
when the draft is finalized. Until then:

- for the current maturity of each feature, see [Feature Status](feature-status.md);
- for how versions and stability work, see the [Versioning Policy](README.md);
- for planned direction, see the [Roadmap](../roadmap.md).

### Changes during the draft

Most pages are **Candidate**, and the [Versioning Policy](README.md#core-rules) requires a notice
when a Candidate feature changes. Those notices are listed here, newest first, one entry per
publication. Only **substantive** changes — those that affect conformance — are listed; editorial
changes are not. What counts as which, and what an entry contains, is set by the
[Versioning Policy](README.md#classes-of-change).

The list begins with the publication of **2026-09-08**; earlier draft history is in the
repository's commit log.

#### 2026-12-09 — Repeated section names; data faults never stop a stream; choices compare values

**Sections.** A section name may now repeat. Previously each name had to be unique, and a repeat
was reported and renamed (`users` → `users_2`).

- A later section with the same name **continues** the earlier one: its records are appended in
  document order ([Repeating a section](../the-structure/introduction/data.md#repeating-a-section)).
- A name is **bound** to one schema at its first appearance. Schemas are compared by reference
  name, so an alias of `$schema` does not match it.
- Using a bound name with another schema reports the new code **`mismatched-section-schema`**. The
  section is **never renamed**: its records continue the name under its first-bound schema.
- A name whose data spans more than one section loads as a **collection**; a single object becomes
  one record. Keeping only the latest object is left to the application.
- An undefined schema on a bound name keeps the first-bound schema; on a new name, each record is
  reported invalid with `undefined-schema`.
- **`duplicate-section-name` is retired**; nothing reports it.
- A writer emits each name once and does not restore the original interleaving
  ([Record & Document Output](../serialization/document-output.md#sections)).

**Streaming.** Section names are bound in a stream exactly as in a document, and **a fault in the
data never stops a stream**. Previously an undefined schema and invalid header definitions were
fatal.

- Only a source or transport failure, cancellation, or a buffer overflow is fatal
  ([Streaming Error Model](../streaming/error-model.md#data-faults-never-stop-a-stream)).
- A fault in a header is reported on the records after it, in a new optional **`headerError`**
  field of the first item; that record is still delivered if valid
  ([Header faults](../streaming/stream-items.md#header-faults)).
- Records under a header with no usable schema are each a record-error item.

**Constraints.** `choices` compares **values of the declared type**, not their spelling: an
escaped string equals the same string written directly, `0xff` equals `255`, and `1.50m` equals
`1.5m` ([Constraints compare values](../schema-definition-language/memberdef.md#constraints-compare-values)).
This was not stated before, and a decimal `choices` list could reject every value.

`min` and `max` on a temporal member compare at the **declared type's precision**: a `date`
member compares dates alone and a `time` member the time of day alone, whatever the value or bound
was written as ([Date and Time](../schema-definition-language/data-types/date-and-time.md#comparison-is-scoped-to-the-declared-type)).

**Breaking.** Yes, for readers and stream producers. A reader no longer renames a repeated section
(`users_2` disappears from its output), and a stream that reused a name with a new schema now
reports `mismatched-section-schema` instead of switching schemas. The streaming fault changes are
compatible: a stream that used to stop now continues.

## See Also

- [Versioning Policy](README.md) · [Feature Status](feature-status.md) · [Roadmap](../roadmap.md)
