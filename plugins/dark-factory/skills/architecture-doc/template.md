# Architecture

<!-- Software Architecture Document (SAD). Written by the architecture-doc skill in project.language; headings stay in English. Keep it short and true: every line visible in the code, in the docs, or confirmed by a person. Unknowns: `TODO (ask: …)`. -->

**Last checked:** YYYY-MM-DD against `<base branch>@<short sha>` · **Status:** current / target sections marked **target**

## 1. Goals and constraints

- **What the system is for:** one or two sentences (from `project.goal` and `00-problem-analysis.md`).
- **Constraints:** technical, organizational or legal limits the design must respect (stack, hosting, regulations, deadlines).

## 2. System context

Who and what the system talks to (C4 level 1).

```mermaid
flowchart LR
  user([Role]) --> sys[System]
  sys --> ext[(External system)]
```

| Actor or external system | Direction | What is exchanged | How (protocol, connector) |
|---|---|---|---|

## 3. Modules

The units of work the factory plans by. Ticket **Module** values must be one of these names. Two tickets can run in parallel only in different modules with no dependency between them.

| Module | Responsibility | Owned paths | Depends on | Entities it owns |
|---|---|---|---|---|

## 4. Data model

The persisted entities and how they relate.

```mermaid
erDiagram
  COMPANY ||--o{ ORDER : places
  ORDER ||--|{ ORDER_LINE : contains
```

| Entity | Purpose | Key fields (type) | Relationships | Owner module | Defined in (path) |
|---|---|---|---|---|---|

## 5. Data structures

The in-code shapes every ticket touches: shared types, DTOs and payloads, value objects, enums, and lifecycles.

### Shared types

| Name | Kind (DTO, value object, enum, event…) | Fields or values | Used by (modules) | Defined in (path) |
|---|---|---|---|---|

### Lifecycles

One state diagram per entity with a status field. Transitions name who triggers them.

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> approved : reviewer approves
  approved --> [*]
```

### Invariants

Rules the data must always satisfy, and where they are enforced (database constraint, validation, domain code).

| Invariant | Enforced in (path) |
|---|---|

## 6. Storage and data lifecycle

| Store | Technology | What it holds | Isolation (tenant, company) | Retention and personal data |
|---|---|---|---|---|

- **Schema changes:** tool and path of the migrations; rules (ex. never edit an applied migration).
- **Seed and test data:** where it lives (`repo.test_setup`).

## 7. Interfaces and contracts

Contracts live in `repo.contracts`; this table only indexes them.

| Contract | Owner (module or project) | Consumers | Payload types (section 5) | File | Status |
|---|---|---|---|---|---|

## 8. Decisions

| ID | Date | Status | Decision | Why | Detail |
|---|---|---|---|---|---|
| ADR-1 | YYYY-MM-DD | accepted | | | Project `decisions/…` or below |

<!-- Without a claude.ai Project, add short detail blocks here: ### ADR-n — Title · Context · Options · Decision · Consequences. -->

## 9. Risks and technical debt

| Risk or debt | Impact | Mitigation or ticket |
|---|---|---|

## 10. Glossary

| Term | Meaning |
|---|---|
