---
name: architecture-doc
description: Write, update or audit the project's Software Architecture Document (SAD) in factory/project/docs/04-architecture.md, built from the real code, the planning docs and a short interview — system context, modules (the same Module names tickets use), data model, data structures and lifecycles, storage, contracts, decisions (ADR) and risks. Audit mode finds drift between the SAD and the code. Use for "write the SAD", "document the architecture", "document the data model / data structures", "architecture document", "update the SAD after this change", "add an architecture decision / ADR", "is the architecture doc still true?", in any language.
---

# Architecture document (SAD)

Describes how the system is built, so planners split work along real seams, the implementer doesn't open parallel paths and the reviewer can check a PR against decisions already taken. The goal isn't a long document: it is a short, true one. Every statement is either visible in the code, written in the docs, or confirmed by a person.

**Project extensions.** Before anything else, read these files if they exist and apply them as `factory/EXTENDING.md` says: `factory/project/extensions/architecture-doc.md` and `factory/project/context.md` (sources this skill should use). **Add** blocks go in at their place, **Replace** blocks are followed instead of the generic section. Locked sections are never replaced. A block whose heading doesn't exist is ignored and reported as "ATTENTION — extension …".

## 0. Load the context

1. Read `factory/project/config.md` (or, inside a claude.ai Project, the doc with that path) and `factory/rules.md`. If there is no config, ask for the minimum (project name, language, repo) and continue.
2. Write the SAD and talk to the person in `project.language`. Section headings of the template, IDs (`ADR-n`, `R-x.y`), Module names and code identifiers (entities, types, fields, enum values) stay as they are.
3. Read `factory/project/docs/00-problem-analysis.md` (constraints), `01-requirements.md` (constraints and data rules: isolation, retention, traceability) and `02-product-backlog.md` (the **Module** values tickets already use). If they don't exist, say so once and continue from the code.
4. Read the existing `factory/project/docs/04-architecture.md`, if any.
5. If `claude.project` is not `—` and the session can reach it, search it for `decisions/` and `diagrams/` docs about architecture.

## 1. Pick the mode

| If the request is… | Mode |
|---|---|
| No `04-architecture.md` yet, or "write / rebuild the SAD" | *Create* |
| A change was merged or planned that touches the architecture ("update the SAD", "we moved to X") | *Update* |
| "Add a decision", "record why we chose X" | *Decision* |
| "Is the SAD still true?", "check the architecture doc", or a close review flagged drift | *Audit* |

If unclear, ask as multiple choice with the most likely mode first, marked **(recommended)**.

## 2. Read the system (Create, Update, Audit)

Explore before writing; never describe the architecture from memory or from the stack's usual shape.

- `repo.stack`, `repo.contracts`, `repo.test_setup` and `repo.tests` from the config.
- The repo tree two or three levels deep, manifests (package, composer, pyproject, go.mod…), entry points, container and CI files, environment examples (names only, never values).
- Where modules begin and end: top-level folders of own code, routing, service or package boundaries.
- **Data, in depth:** entity and model definitions (ORM models, schema files, entity configs), migrations, shared types and DTOs, enums, status fields and the code that changes them, database constraints and validation rules. Read the definitions themselves, not just file names: fields, types, relations, cardinality.
- External systems: APIs called, queues, storage, identity providers, connectors. Name them; don't copy URLs that hold credentials.
- **Related projects** (`project.related`, unless `—`): read their `04-architecture.md` when you can, to name shared contracts the same way on both sides.

Note each fact with where you saw it (path). That list is the evidence for step 4.

## 3. Ask what the code can't tell

In one message, at most 3 questions, each with your best proposal so the answer can be "yes". Worth asking: why a non-obvious choice was made, which entity owns a field that several modules write, invariants the code doesn't enforce yet, retention and personal-data rules, boundaries the team wants but the code doesn't show yet.

Don't ask what the code or the docs already answer. What stays unknown is written as `TODO (ask: <who or what>)`, never guessed.

## 4. Write with the template

Use the SAD template (`template.md` next to this skill; if missing, `${CLAUDE_PLUGIN_ROOT}/skills/architecture-doc/template.md` or `plugins/dark-factory/skills/architecture-doc/template.md` in https://github.com/EnmanuelVarelaPividori/dark-factory).

- **Short.** Tables and diagrams over prose. A section with nothing true to say holds one line saying so; don't pad.
- **Diagrams in Mermaid**, inside the markdown, so they live and diff with the code: system context (C4 level 1), the data model (`erDiagram`) and one `stateDiagram-v2` per entity with a status field. Detailed ones go in the claude.ai Project `diagrams/`.
- **Modules** are the contract with the factory: the planning job and the parallel runner use the **Module** field of tickets to decide what can run at the same time. One row per module, with its owned paths and what it depends on. Names match what `02-product-backlog.md` and open tickets already use; if they differ, list the mismatch and ask which name wins.
- **Data model:** every persisted entity, with key fields and types, relationships with cardinality, the module that owns it and the path where it is defined. One owner per entity; if several modules write it, say so and list it under *Risks and technical debt*. Large models: the core entities in the diagram, the rest in the table.
- **Data structures:** the shared types tickets pass between modules (DTOs, payloads, value objects, enums, events), with their fields or values and where they are defined. Skip types private to one file. Enum values and status names are copied exactly from the code.
- **Lifecycles and invariants:** for each status field, the states, the transitions and who triggers them, as the code does it today. Each invariant names where it is enforced; one the code doesn't enforce is marked **not enforced**.
- **Storage:** each store, what it holds, how tenants or companies are isolated, retention and personal data, where migrations live and their rules.
- **Contracts:** point to `repo.contracts` and list each shared API with its owner and consumers. Don't copy the contract.
- **Decisions:** one row per `ADR-n` with status (`proposed` / `accepted` / `superseded by ADR-m`), the decision in one line and its why in one line. Detail goes in the Project (`decisions/<YYYY-MM-DD>-<topic>.md`) when there is one; otherwise a short block under the table.
- **Core vs. configuration vs. client:** if the code mixes client logic into the core, list it under *Risks and technical debt*.
- Never write secrets, hostnames with credentials, personal data or real customer names.

## 5. Mode details

**Create.** Steps 2 → 3 → 4, then *Show and save*.

**Update.** Read the merged PRs or the planned change, update only the sections it touches, bump the *Last checked* line. A change that reverses an accepted decision adds a new ADR that supersedes it; never edit the old one's decision.

**Decision.** Ask for context, options considered and the choice (one message, proposals included). Add `ADR-<next>` as `proposed` unless the person says it's already agreed. If it changes modules, entities, data structures or contracts, update those sections in the same change.

**Audit.** Compare every section with the code and the docs; change nothing until the person confirms. Report in one table — section · what the SAD says · what is true now (with path) · proposed fix — with what would mislead the runners first (wrong module boundaries, entities or fields that no longer exist, enum values or states that changed, missing contracts, broken decisions). Also check: modules used by tickets but missing from the SAD, entities or migrations added since *Last checked*, invariants marked **not enforced** that now are, ADRs still `proposed` after a sprint or a month. Then offer fixes in batches: **Apply (recommended)** · **Pick some** · **Only report**.

## 6. Show and save

1. Show the full draft (Create) or the diff (Update, Decision, Audit fixes), plus the open `TODO (ask: …)` items.
2. Wait for explicit confirmation before writing.
3. Write `factory/project/docs/04-architecture.md`. Inside a claude.ai Project, also save it there with the same path if you can; if not, say the Project copy is stale.
4. If Module names, entity names or enum values changed, list the open tickets whose **Module** no longer matches and offer `ticket-quality` *Audit mode* to fix them.
5. Ask: **New branch and PR (recommended)** · **Push to the current branch** · **Don't commit yet**. One change per commit, saying what and why.

## Don't

- Describe what the code doesn't do as if it did. A target architecture is marked as **target**, with the tickets that get there.
- Invent fields, relations, states, reasons for decisions or module owners.
- Rewrite an accepted ADR; supersede it.
- Paste contracts, research or long rationale into the repo when a claude.ai Project exists.
- Create or change tickets: propose them and let `ticket-quality` do it.
