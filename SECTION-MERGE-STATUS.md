# Repeating a section name — status and resume anchor

## ▶ RESUME HERE (2026-12-09)

**Feature.** A repeated section name no longer always errors. Same name + same schema + both
collections → the later section *continues* the earlier one (records appended). This lets
write-ahead logs / journals interleave record kinds.

**Where we are.**
- Spec: drafted, **uncommitted, unreviewed** in this repo's working tree — `the-structure/introduction/data.md`
  (new "Repeating a section"), `parsing-and-errors/{error-accumulation,error-model,error-codes}.md`,
  `streaming/schema-and-state.md`, `serialization/document-output.md`, `the-collections/data-streaming.md`,
  `conventions.md`.
- io-test-cases: **no merge cases yet** (its dirty tree is decimal/datetime work).
- io-js and the other ports: **not started**. io-js still renames every duplicate; its CHANGELOG
  describes that.

**Rules as drafted (the decisions).**
1. First section carrying a name binds it to a schema (named, else default). Fixed at first appearance.
2. Header resolution: `---` → `data` + default schema, never inherits; `--- n` → inherits n's binding
   (default if unbound); `--- $s` → name `s`; `--- n: $s` → explicit.
3. Different schema → `mismatched-section-schema` (new code), on the later header, which is renamed.
4. Only collections continue. An object on either side → `duplicate-section-name` (kept), later renamed.
   Kind fixed by first section holding data; an empty section fits either kind.
5. Both faults apply → report mismatched-section-schema only (one header, one error).
6. A renamed section is never continued; each faulting header is renamed afresh (`data`, `data_2`, `data_3`).
7. Cross-name order is not retained in the document model (streams keep it).
8. Streaming: mismatched-section-schema is **fatal** (breaking change: reusing a name with a new schema
   in a stream now ends it).

**Next, in order.**
1. Review and commit the spec draft (owner decision on rule 8's breaking change in particular).
2. Add `mismatched-section-schema` to the error-code grid/CATALOG; add test-cases (merge, restate schema,
   bare `---` conflict, object+collection, empty section, rename counters, stream fatal).
3. Implement in io-js (parser section binding + merge; renaming only on fault), update CHANGELOG.
4. Other ports follow the corpus.

**Open to confirm.** Rule 8 breaking change; whether `error-codes.md` needs the new code beyond the one-line diff.
