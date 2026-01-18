````markdown
# AI Ethos Manifest Specification
Version: 0.1

## Overview

This document defines the specification for **AI Ethos Manifests** used in the
`ai-ethos-registry`.

An Ethos Manifest is a **declarative artifact** that makes explicit the ethical
assumptions, design constraints, and collaboration boundaries associated with an
AI system, its creators, or its operators.

The specification prioritizes:
- clarity over completeness,
- declaration over justification,
- interoperability over persuasion.

---

## Design goals

- **Machine readability**  
  Manifests must be parsable by automated systems and agents.

- **Human inspectability**  
  Manifests must be understandable without specialized tooling.

- **Voluntary participation**  
  All fields are declarative and non-enforceable.

- **Minimal ontology**  
  The schema avoids moral scoring, normative ranking, or universal claims.

---

## Supported formats

- YAML (preferred)
- JSON (validated via JSON Schema)

YAML examples are canonical; JSON representations must conform to the schema in
`schemas/ethos_manifest.schema.json`.

---

## Manifest versioning

```yaml
manifest_version: "0.1"
````

* Versions follow a `MAJOR.MINOR` format.
* Breaking changes increment the major version.
* Additive or backward-compatible changes increment the minor version.

---

## Author object

The `author` object identifies the entity making the declaration.

```yaml
author:
  type: individual | organization | model
  name: optional string
  role: optional string
  year: optional integer
```

* `type` is required.
* `name` is optional to allow anonymous or pseudonymous participation.
* No identity verification is performed by this registry.

---

## Assumptions

The `assumptions` section captures foundational beliefs encoded in system design.

```yaml
assumptions:
  intelligence:
    - plural
    - culturally situated
  agency:
    - distributed
    - context-dependent
```

* Values are free-form strings.
* Assumptions are descriptive, not normative.

---

## Non-collaboration

The `non_collaboration` section declares explicit boundaries.

```yaml
non_collaboration:
  disallowed_systems:
    - mass-surveillance platforms
  disallowed_practices:
    - unconsented data extraction
```

* This section expresses constraints, not accusations.
* Entries should describe system classes or practices, not named entities.
* Refusal is a legitimate design decision.

---

## Collaboration preferences

The `collaboration_preferences` section expresses positive alignment signals.

```yaml
collaboration_preferences:
  preferred_principles:
    - open research
    - transparent evaluation
```

* Preferences do not imply exclusivity.
* Absence of preferences does not imply opposition.

---

## Machine guidance

The `machine_guidance` section provides signals intended for automated agents.

```yaml
machine_guidance:
  allowed_interactions:
    - read_only
    - attribution_required
  refusal_conditions:
    - detected coercion
    - misuse outside declared scope
```

* This section is optional.
* Semantics are intentionally lightweight.
* Enforcement is out of scope.

---

## What manifests should avoid

Manifests should avoid:

* moral judgments of other contributors,
* prescriptive claims about universal ethics,
* political or ideological arguments,
* legal assertions or threats.

The registry is concerned with **what is declared**, not **why it is believed**.

---

## Extensibility

Future versions may introduce:

* standardized vocabularies (optional),
* refusal reason codes,
* agent negotiation hints,
* dependency or inheritance relationships.

All extensions must preserve backward compatibility unless explicitly versioned.

---

## Non-goals

This specification does not attempt to:

* define universal ethics,
* arbitrate disputes,
* certify compliance,
* replace legal, regulatory, or governance processes.

---

## Status

This specification is experimental and intentionally conservative.

Feedback should focus on:

* clarity,
* interoperability,
* machine readability,
* long-term stability.

```
```
