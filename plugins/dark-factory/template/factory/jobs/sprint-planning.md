# Job: planning

Suggested model: Opus. Proposes the plan for the next period: which tickets, in what order, and which can run at the same time. A scheduled run only reads and reports. With a person in the session ("plan the next sprint", "replan the sprint"), it applies the plan they approve. The file is named `sprint-planning.md`; it covers every `work.method`.

## Project extensions

If they exist, apply `factory/project/extensions/sprint-planning.md` and `factory/project/context.md` as `factory/EXTENDING.md` says. A block whose heading doesn't exist is ignored and reported in the output.

## 0. Is it time to plan?

Read `factory/project/config.md`. With a person, always plan; if they ask to replan mid-period, the period is what's left of the current one. A scheduled run plans when:

| Method | Plan when | Period |
|---|---|---|
| Scrum | The next sprint starts within 3 working days (a future sprint in Jira; without Jira sprints, `sprint.reference_date` + multiples of `sprint.weeks`) | The next sprint |
| Kanban | Every run | The next 2 weeks at `kanban.throughput_per_week` |
| Waterfall | Every run | The current milestone and the next one in `factory/project/docs/03-delivery-plan.md` |

If not: end with a single line, "Nothing to plan this week" (in `project.language`).

## 1. Data

- **Jira** (`jira.cloud_id`, `jira.project`), narrow JQL, at most 100 per query (page if needed): every ticket not Done, with key, summary, status, priority, labels, `jira.sp_field`, `jira.sprint_field`, epic, issue links, and the **Module**, **Dependencies** and **API contract** lines of the description.
- **Docs:** `02-product-backlog.md` (dependencies, priorities) and `03-delivery-plan.md` (current plan, milestones).
- **Related projects** (`project.related`): their open tickets that this project's tickets depend on, or that depend on this project, with status and sprint.

## 2. Dependency graph

- An edge A → B when B is blocked by A: Jira links, the ticket's **Dependencies**, the story's dependencies in the backlog.
- **Contracts first:** when B only consumes an API that A builds and a contract ticket C exists, the edge is C → B, not A → B. Without a contract ticket, report it and propose one.
- **Shared test setup first:** if `repo.test_setup` is `—`, the setup ticket goes in the first wave; without one, report it.
- **Other projects:** an edge from a related project's ticket carries that ticket's sprint or date. If it isn't planned there, report it.
- **Cycles:** report them with their keys; those tickets stay out until a person breaks the cycle.

## 3. Fill the period

- **Capacity.** Scrum: `team.size` × `sprint.velocity_per_person` SP, minus what carries over (say whether the velocity is measured or `(estimated)`). Kanban: 2 × `kanban.throughput_per_week` tickets. Waterfall: the milestone's tickets, checked against its date at the recent pace.
- **Order:** MUST, SHOULD, COULD; then Jira priority; then the order in `03-delivery-plan.md`.
- A ticket enters only when each blocker is Done, already in this period's plan, or (API) its contract is. Stop at capacity; the rest stays in the backlog.
- Tickets without `factory:ready` can be planned, marked "refine first" (`ticket-quality`).

## 4. Waves

- Wave 1: planned tickets with no blocker inside the period. Wave n: tickets whose blockers are in earlier waves.
- Inside a wave, tickets can run at the same time, except two with the same **Module** or without one: mark them as one after the other. If `factory/project/docs/04-architecture.md` exists, two modules where one *Depends on* the other count as the same; a **Module** not in its table is flagged.
- **Critical path:** the longest chain by size. If it doesn't fit in the period, say so and what to cut or split.
- Suggest which wave 1 tickets a person could give `factory:go`, up to `factory.parallel` + the developers' WIP (`rules.wip_per_person`). Never set `factory:go` yourself.

## 5. Apply (only with a person)

Show the plan and ask: **Apply (recommended)** · **Adjust** · **Cancel**. On apply: set the sprint in Jira (scrum), and update `03-delivery-plan.md` with the period's tickets and a Wave column. Then ask: **New branch and PR (recommended)** · **Push to the current branch** · **Don't commit yet**. A scheduled run never applies.

## Output

In `project.language`:

```
Planning <jira.project> — <next sprint | weeks of <date> | milestone>
Capacity: <X SP or tickets> (<how computed>, measured | estimated) · Planned: <Y> · Left in backlog: <Z>

Wave 1 — can start now, in parallel: ABC-1 (3 SP, <module>) · ABC-4 (2 SP, <module>)
Wave 2 — after wave 1: ABC-2 ← ABC-1 · ABC-5 ← contract ABC-3
Critical path: ABC-1 → ABC-2 → ABC-7 (<n> SP) — fits | doesn't fit
Suggested factory:go: ABC-1, ABC-4

Attention
- Missing contracts: …
- Waiting on other projects: …
- Cycles: …
- Refine first: …
```

Show the input numbers of each calculation so they can be checked.
