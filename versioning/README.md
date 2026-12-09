---
status: informative
description: How the Internet Object specification is versioned, and the stability tiers that govern each feature.
---

# Versioning Policy

This page defines how the **Internet Object specification** is versioned and how the stability of
each feature is governed, so the specification can be published and evolve continuously without
being a perpetual draft. It follows the model used by mature standards (CSS module levels, TC39
stages, Kubernetes alpha/beta/GA): a written policy plus a per-page status index, with stability
tracked per page rather than as one global label. For where each page currently stands, see
[Feature Status](feature-status.md).

## What is versioned

- **The format specification** carries a major version (for example, "Internet Object 1.0"). A
  backward-incompatible change to the format requires a new major version (2.0).
- **Sub-protocols** built on the format — for example [Streaming](../streaming/README.md) — carry
  their own version (the Streaming Protocol is at v1) and advance on their own clock.
- **Implementations** are not versioned by this document. They follow their own Semantic
  Versioning and declare which specification version they implement. The specification's clock and
  an implementation's release clock are independent.

## Stability tiers

Every feature carries exactly one tier. Tiers are tracked per feature, not per specification
release.

| Tier | Meaning | May change |
| ---- | ------- | ---------- |
| Stable | Part of the frozen specification contract. | Only in a new specification major |
| Candidate | Feature-complete and under review; intended to become Stable. Not yet part of the frozen contract. | With notice, before it graduates |
| Draft | Provisional; still evolving. Use at your own risk. | At any time |
| Deprecated | Still specified; scheduled for removal. | Removed in the next specification major |
| Reserved | Syntax or semantics reserved for future definition; not yet specified. | May be defined at any time |
| Informative | A non-normative page (guides, rationale, appendices); carries no maturity guarantee. | n/a |

As analogues: Draft is close to TC39 Stage 1–2 or Kubernetes alpha; Candidate to Stage 3
(candidate) or beta; Stable to Stage 4 or GA.

## Core rules

- A **Stable** feature MUST NOT change incompatibly except in a new specification major.
- A **Candidate** feature is feature-complete and SHOULD be treated as near-final, but MAY still
  change — with a notice in the [Version History](version-history.md) — before graduating to
  Stable.
- A **Draft** feature MAY change or be removed at any time and MUST be clearly marked.
- A feature MUST be **Deprecated** for at least one major cycle before removal.
- Each page declares its tier in a `status:` field in its front matter; the
  [Feature Status](feature-status.md) page is generated from those fields, so the dashboard never
  drifts from the pages. To change a status, edit the page's `status:` and regenerate.

## Graduation and deprecation lifecycle

```text
(proposed) → Draft → Candidate → Stable → Deprecated → Removed
                │         │
                └─────────┴── may still change while Draft or Candidate
```

- **Draft → Candidate:** the design is complete and reviewed.
- **Candidate → Stable:** behavior is final and consistent across implementations; graduation is
  announced in the Version History. Two further conditions apply, and both are deliberate:

  1. **More than one implementation.** "Consistent across implementations" cannot be established by
     the implementation the specification was written alongside. Until a second, independent
     implementation has been built from these pages and agrees, a promotion would be
     self-certification.
  2. **A soak period of at least three months** after the reference implementation is publicly
     released. A specification is a claim about what people will need; that claim is tested by use,
     not by review. Three months of real documents finds the assumptions no reviewer thought to
     question.

  Consequently **no page is Stable today, and none is expected to be for some time.** That is the
  policy working, not a backlog.
- **Stable → Deprecated → Removed:** with a replacement and a target major.

## Relationship to implementations

- An implementation MAY implement Candidate or Draft features but SHOULD mark them as such in its
  own API (for example, SemVer-exempt or `@experimental`).
- A feature is normally promoted to **Stable** only once it is interoperably implemented and
  verified — for example, by a shared conformance suite. Until then it stays Candidate.
- Implementations declare the specification version and which Candidate or Draft features they
  include.

## 1.0 readiness checklist

Declare a specification major (such as 1.0) final when:

- [ ] The Stable surface (structure, core values and types, collections, core schema and
      validation) is one the specification will commit to keeping until 2.0.
- [ ] Each Stable feature is interoperably implemented and verified.
- [ ] All not-yet-final features are explicitly marked Draft or Candidate, not silently shipped
      as Stable.
- [ ] [Feature Status](feature-status.md) is complete and reviewed.
- [ ] The deprecation and breaking-change process here is adopted.

## Classes of change

Every change to the specification falls into one of four classes, following the classes of change
in the [W3C Process](https://www.w3.org/policies/process/#correction-classes). A change **affects
conformance** if it can turn a conforming document, reader or writer into a non-conforming one, or
the reverse, or settle a case whose conformance was unclear.

| Class | Change | Examples | Recorded |
| ----- | ------ | -------- | -------- |
| 1 | **No change to text content** | A broken link, markup, layout | No |
| 2 | **Editorial** — does not affect conformance | Rewording; a clarification that leaves behavior unchanged; a new example; restructuring the documentation itself (reorganising pages or moving content between them) | No |
| 3 | **Substantive** — affects conformance, adds no feature | A changed rule; a renamed or retired error code; a change in how a fault is recovered | Yes |
| 4 | **New feature** | A new construct, type, field or error code | Yes |

Classes 3 and 4 are **substantive changes**. When it is unclear whether a change affects
conformance, it is treated as substantive.

## Recording changes

- A substantive change, and every feature graduation, **MUST** be recorded in the
  [Version History](version-history.md). Class 1 and 2 changes are not recorded there; the
  repository's commit log keeps them.
- There is **one entry per publication** that carries a substantive change, newest first, headed
  by the publication date and a short title. The entry says what changed for an implementation,
  names any new or retired error code, states whether the change is **breaking** (turns something
  conforming into something non-conforming), and links to the pages that state the new rule.
- A substantive change updates **every page** that describes the affected behavior, in the same
  publication, so no page contradicts another.
- Pages state the rules as they are. How a rule changed belongs in the Version History, not in the
  page.

Day-to-day finalization work is tracked in the [Roadmap](../roadmap.md).

## See Also

- [Feature Status](feature-status.md) — the current tier of each feature
- [Roadmap](../roadmap.md) — the finalization plan
- [Version History](version-history.md) — the specification changelog
- [Conformance Requirements](../conformance/requirements.md) — what a conformant implementation must do
