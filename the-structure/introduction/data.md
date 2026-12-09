---
status: candidate
description: The data section — section separators, objects, and collections.
---

# Data Sections

The data section is where the actual data of an Internet Object document resides. A document
can have one or more data sections, each introduced by a separator line (`---`) and optionally
labelled with a section name and schema. The data itself is either a single object or a
collection of objects, giving a flexible yet structured way to represent information. The
diagram below shows the shape of a data section.

![Internet Object document data section structure](../../.gitbook/assets/data-section-syntax.png)

## Structure overview

### Section separator line

Each data section begins with a separator line (`---`) that divides the document into distinct
sections. The separator can carry two optional elements:

* **Section name** — identifies the section and its purpose.
* **Schema name** — names the schema that constrains the section, prefixed with `$`.

> **Separator line.** The separator line **MUST** end with a newline (`\n`) or EOF (end of file).

The separator can take several forms, from least to most detailed, each ending with a newline
(`\n`) or EOF:

* **Without name and schema** — the simplest form, just the separator (`---`).
* **With section name** — the separator followed by a name (`--- employee`).
* **With section name and schema** — a name and schema name, separated by a colon
  (`--- employee : $employee`).
* **With only schema** — the separator followed by just the schema name (`--- $employee`).

### Rules for section names and schemas

* **What a section name may contain** — a section name is a **bare name**: letters, marks,
  digits, `-` and `_`. It has **no quoted form**, so unlike a member name it cannot carry a
  colon, a comma, a space, or any other structural character. See
  [Section names are bare names](#section-names-are-bare-names) below.
* **Omitting the section name** — when the name is omitted, it is derived from the associated
  schema (e.g. `--- $employee` implies the section name `employee`). A name may be spelled, or
  derived, any number of times; a repeat is governed by
  [Repeating a section](#repeating-a-section) below.
* **Default section name and schema** — if both the name and schema are omitted, the section
  name defaults to `data` and the document's default schema is used.
* **One schema per name** — a section name is bound, at its first appearance, to one schema, and
  it **MUST NOT** later be used with a different one. A document that does so is **invalid**, but a
  parser still recovers from it: the error is reported and the section's records are kept under
  the name as written. A section name is **never renamed**. See
  [Repeating a section](#repeating-a-section).

### Section names are bare names

The separator line is read to the end of the line, so a section name has no delimiters to mark
where it stops. It is therefore a **bare name** and the only one in the format that cannot be
quoted:

```
sectionName = ( letter | mark | digit | "-" | "_" )+
```

This is narrower than a member name, which may be quoted and can then contain anything at all.
The asymmetry is deliberate — a member name sits inside a record, where the quotes bound it,
whereas a section name sits on a line of its own.

Two obligations follow, one for each side.

**A reader MUST reject a name outside that set** and report `invalid-section-name`. It must not
accept a prefix and discard the rest: the production is anchored, so `--- a,b: $x` is an error
rather than a section named `a`, and leading or trailing spaces are not part of the name and are
not silently absorbed. Accepting a truncated name would change the data with no diagnostic —
the one outcome the format does not tolerate.

> **Known implementation gap.** The reference implementation currently truncates rather than
> reporting: `--- a,b: $x` reads the name as `a` and surfaces only a downstream `unexpected-token`,
> and `---  lead: $x` silently drops the leading space. Tracked as
> [ISSUE-20](https://github.com/maniartech/io-test-cases/blob/master/ISSUES.md).

**A writer MUST NOT emit a section name it cannot read back.** When converting foreign data whose
keys fall outside the set — `code:en`, `a,b`, a key with a leading space — the multi-section layout
is simply unavailable, and the writer **MUST** fall back to a single section, where those keys
become ordinary member names and may be quoted:

<!-- io:test skip -->
```ruby
# data: { "code:en": […], "a,b": […] }
# WRONG - neither name survives the round trip
--- code:en: $a
--- a,b: $b

# RIGHT - one section; the keys are member names, which may be quoted
--- $schema
{ "code:en": […], "a,b": […] }
```

See [Record & Document Output](../../serialization/document-output.md#sections).

### Repeating a section

A section name identifies a **kind** of data. Repeating it is how a producer that does not control
the order of its output — a write-ahead log, an event journal — appends records of several kinds,
interleaved, to one document. The later header does not start a new section; it **continues** the
earlier one.

> The first section to carry a name **binds** it to a schema: the one it names, otherwise the
> document's default schema. A later section with the same name **continues** the first — its
> records are appended to the same collection, in document order.

<!-- io:test skip -->
```ruby
--- orders: $order        # "orders" is bound to $order
~ 1001, ...
--- users: $user          # "users" is bound to $user
~ alice, ...
--- orders                # continues "orders"; the schema is inherited
~ 1002, ...
--- users: $user          # continues "users"; restating the schema is allowed
~ john, ...
```

The document holds two collections: `orders` with two records and `users` with two.

#### How a header resolves its schema

| Header | Name | Schema |
| ------ | ---- | ------ |
| `---` | `data` | **always** the default schema |
| `--- n` | `n` | the schema `n` is bound to; if `n` is not yet bound, the default schema |
| `--- $s` | `s` (derived) | `$s` |
| `--- n: $s` | `n` | `$s` |

Three consequences are worth stating, because each could be misread:

* **A bare `---` never inherits.** It means the default schema, always. If `data` is already bound
  to a different schema, a bare `---` is `mismatched-section-schema`. A header that *spells* the name (`--- data`)
  inherits like any other.
* **The binding is fixed at first appearance.** It is never upgraded later. A name first used
  without a schema is bound to the default schema, and cannot afterwards be given another:

  <!-- io:test skip -->
  ```ruby
  --- users: $user
  ~ alice, ...
  --- users                 # ✓ continues "users" under $user

  --- orders
  ~ 1001, ...
  --- orders: $order        # ✗ mismatched-section-schema — "orders" is bound to the default schema
  ```

* **A derived name follows the same rule.** `--- $order` is the name `order` with the schema
  `$order`; it continues a section named `order` only if that name is bound to `$order`. A
  mismatch on such a header is reported against the derived name.

#### How two schemas are compared

> Two headers agree on a schema when they name the **same schema reference**. A reader **MUST**
> compare the names, and **MUST NOT** compare what they resolve to. The default schema is one
> identity, whether it is defined in the header as `$schema` or supplied out of band, so
> `--- users` (unbound, hence the default) and `--- users: $schema` agree.

Comparing names is deliberate. It is decided from the header line alone, before any definition is
resolved, so a stream reader can apply it as each header arrives. It also means an alias does not
make two names equal:

<!-- io:test skip -->
```ruby
~ $person: { name: string, age: int }
~ $schema: $person
--- users                 # bound to the default schema
~ alice, 30
--- users: $person        # ✗ mismatched-section-schema — $person is not $schema, though it aliases it
~ bob, 25
```

A producer that wants to repeat a section restates it the same way each time, or omits the schema
after the first header.

#### A schema mismatch

> A section name **MUST NOT** be used with a schema other than the one it is bound to. A reader
> that meets such a header **MUST** report `mismatched-section-schema` on that header, and
> **MUST** then treat the section as continuing the name: its records are appended to the same
> collection and validated against the **first-bound** schema, not the one the faulting header
> names. A reader **MUST NOT** rename the section, and **MUST NOT** drop its records.

<!-- io:test skip -->
```ruby
--- orders: $order
~ 1001, ...
--- orders: $user         # ✗ mismatched-section-schema — "orders" is bound to $order
~ alice, ...              # appended to "orders", validated against $order
```

`orders` holds both records. The header carries the error; `alice` is checked against `$order`, and
if she does not fit it she carries her own validation errors as well. The author's name is kept as
written: renaming the section would put the data somewhere the author never asked for.

> The error **SHOULD** also carry the position of the header that **first bound** the name, so an
> editor can show both lines — "bound here, changed here" — without scanning the document again.
> A reader that cannot keep that position **MAY** omit it; the code and the faulting header's own
> position are still required.

#### An undefined schema

A header may name a schema that is not defined at all. The reader reports `undefined-schema` on
that header, and what happens to the records depends on whether the name is already bound:

* **The name is bound** (`--- orders: $Missing` after `--- orders: $order`). The section continues
  the name under its first-bound schema, exactly as after a mismatch. The header is both undefined
  and a mismatch, but only `undefined-schema` is reported: one header produces one error.
* **The name is new** (`--- $Missing` as the first use of `Missing`). There is no schema to validate
  its records against, so the name stays unbound and **each** record under that header is reported
  invalid with `undefined-schema`. No unvalidated record is loaded as if it were valid.

A [stream](../../streaming/schema-and-state.md#unknown-schema-switches-are-recoverable) applies the
same two rules.

#### Objects and collections

> A name whose data appears in **one** section keeps the shape it was written in: an object stays
> an object, a collection stays a collection. A name whose data appears in **more than one**
> section **MUST** load as a **collection**, in which each single object is one record and the
> records of every section follow in document order. A reader **MUST NOT** replace one section's
> data with another's, and **MUST NOT** report an error for the change of shape.

<!-- io:test skip -->
```ruby
--- config
{ debug: T }              # "config" holds one object …
--- config
{ debug: F }              # … repeated, so "config" is now a collection of two records
```

The format keeps every record. Whether the latest object should win — a status or configuration
snapshot written now and then — is the **application's** decision, not the reader's: it reads the
last record of the collection.

#### Empty sections

> A section with no data still **binds** its name: the schema rules above apply to every header,
> whether or not data follows it. An empty section contributes no records and does not count
> towards the shape. A name whose every section is empty **MUST** load exactly as a single empty
> section does.

So `--- orders: $order` followed by a second `--- orders`, with no records under either, loads as one
empty `orders` section, and an empty later section with a different schema is still
`mismatched-section-schema`.

#### Order across names

**Order across names is not part of the document model.** Because records are grouped by name,
`orders` and `users` in the first example are two collections, and the fact that an `orders` record
was written between two `users` records is not retained. A consumer that needs the wire order reads
the document as a [stream](../../streaming/README.md), which emits records exactly as they arrive.

### Examples of section separators

#### Separator line without name and schema

The simplest form. It uses the default section name (`data`) and the document's default schema.

```ruby
---
~ John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
~ Jane Doe, 20, Male, {Duke Street, New York, NY}
```

#### Separator line with a section name

Here the section name is `employee`. The schema is the document's default schema.

<!-- io:test skip -->
```ruby
--- employee
~ John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
~ Jane Doe, 20, Male, {Duke Street, New York, NY}
```

#### Separator line with a section name and schema

Here both the name and schema are stated explicitly, as `employee` and `$employee`.

<!-- io:test skip -->
```ruby
--- employee : $employee
~ John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
~ Jane Doe, 20, Male, {Duke Street, New York, NY}
```

#### Separator line with only a schema

Here only the schema is named. The section name is derived from the schema name (`employee`).
If that name is already bound to this same schema, the section
[continues](#repeating-a-section) it. If it is bound to a different one, the header is an error
(`mismatched-section-schema`), and the section still continues the name under its first-bound
schema.

<!-- io:test skip -->
```ruby
--- $employee
~ John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
~ Jane Doe, 20, Male, {Duke Street, New York, NY}
```

### Data

After the separator line comes the data. It is either a single object or a collection of
objects — the flexibility that lets the format carry many kinds of information efficiently.

#### Objects

Objects are structured entities composed of key-value pairs. Each object is written within
curly braces `{}` and may contain nested objects or other values, forming a hierarchy.

#### Collections

Collections are lists of objects, allowing multiple records within one data section. Each
object in a collection is written the same way as a standalone object but belongs to the
broader collection. See [Collection](../../the-collections/collection.md) for record syntax,
type promotion, and validation rules.

#### Root values that are not objects

Unlike JSON, a data section may hold a value that is not an object — an array, or a bare scalar.
Because a record binds values to *names*, such a value is **promoted** into a record under its
positional key:

```ruby
---
[1, 2, 3]                # the record { "0": [1, 2, 3] }
```

```ruby
---
42                       # the record { "0": 42 }
```

The same promotion applies per row in a collection, so `~ [1, 2]` is the record `{ "0": [1, 2] }`.
A writer converting foreign data **MUST** use this binding rather than invent a member name, or its
output would decode differently from the identical document written by hand — see
[Record & Document Output](../../serialization/document-output.md).

### Examples of data

#### Single object

A single object can follow the separator directly.

```ruby
---
John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
```

A single-section document with no header or schema does not need a separator, so the example
above can also be written as:

```ruby
John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
```

#### Collection of objects

A collection lists objects, each prefixed with `~` on its own line:

```ruby
---
~ John Doe, 25, Male, {Bond Street, New York, NY}, [agile, swift]
~ Jane Doe, 20, Male, {Duke Street, New York, NY}
```

### Empty data section

A data section may be empty — just the separator line with no data.

```ruby
---
```

An entirely empty document needs no separator at all.

```ruby
```

### Multi-section document example

A document can include multiple sections, each with its own data:

<!-- io:test skip -->
```ruby
--- $library
# Bookville Library
City Central Library, "123 Library St, Bookville"

--- $books
~ The Great Gatsby, "F. Scott Fitzgerald", 1234567890, T, [Fiction, Classic], 1925
~ "1984", George Orwell, 2345678901, F, [Fiction, Dystopian], 1949, { user123, d"2024-02-20"}

--- subscribers: $users
~ user123, John Doe, Standard, [{2345678901, d"2024-01-20"}]
~ user456, Jane Smith, Premium, []
```

Organized by separators and built from objects and collections, the data section offers a
robust, flexible way to carry data — keeping documents clear, consistent, and effective across
a wide range of applications.

## See Also

- [Header](header.md) — what precedes the `---` separator
- [Objects](../values/object.md) · [Arrays](../values/array.md) — value syntax
- [Collections](../../the-collections/collection.md) — records and collection rules
