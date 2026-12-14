---
name: ticket-quality
description: Create, refine or audit Jira tickets with Dark Factory quality — searches for duplicates in this project and in related ones, uses the ticket template, asks what's missing, applies the Definition of Ready and shows the draft before creating. Audit mode checks a sprint, epic or backlog for DoR gaps, duplicates, ID clashes, dependency order and missing contracts. Use for "create a ticket", "add this to the backlog", "turn this story into Jira", "refine this ticket", "audit the sprint / backlog / epic", or when loading several tickets at once, in any language.
---

# Ticket quality

Turns a need into a ticket the factory can run without asking. The goal isn't creating tickets: it is that every ticket in the backlog stands for real, traceable, ready work.

**Project extensions.** Before anything else, read these files if they exist and apply them as `factory/EXTENDING.md` says: `factory/project/extensions/ticket-quality.md`, `factory/project/extensions/rules.md`, `factory/project/extensions/ticket.md` (applied to the ticket template), and `factory/project/context.md` (sources this skill should use). **Add** blocks go in at their place, **Replace** blocks are followed instead of the generic section. Locked sections are never replaced. A block whose heading doesn't exist is ignored and reported as "ATTENTION — extension …".

## 0. Load the context

1. Find the project configuration in `factory/project/config.md`: in the repo or, inside a claude.ai Project, the doc with that same path (older projects: `factory/proyecto/config.md`). Rules in `factory/rules.md`. If there is no config, ask for the minimum (Jira key, cloudId, docs path, language) and continue.
2. Write the ticket and talk to the person in `project.language`. Headings and field names of the template stay in English.
3. Read the backlog story (`factory/project/docs/02-product-backlog.md`) and the requirements (`R-x.y`, in `factory/project/docs/01-requirements.md`) related to the request. If the request isn't in the docs, say so: it may be new scope. If the docs don't exist yet, say so once and continue from the request.
4. **Related projects** (`project.related`, unless `—`): for each, read its `factory/project/docs/02-product-backlog.md` from its repo when you can (local clone, `gh api repos/<owner>/<repo>/contents/<path>`, or the Project). If you can't, say which ones once and search only their Jira project in step 2.

## 1. Classify the request

| If the request is… | Do this |
|---|---|
| New work, not done yet | Continue with step 2. |
| A log of something already done ("I fixed X", "I did Y") | Don't create a story. Find the ticket it belongs to and propose a comment or subtask there. If there is none, point out that the work was done without a ticket and propose one that meets the DoR, marked as done. |
| A bug | Bug template: steps to reproduce, expected vs. actual, environment, source ticket or PR if known. |
| Several things mixed | Split them into separate tickets before continuing. |
| Matches the `use_when` of a project flow in `factory/project/flows/` | Say which flow and ask: **Follow the flow (recommended)** · **Create a normal ticket**. |
| A check of existing tickets ("audit the sprint", "review the backlog", "is epic X ready?") | Go to *Audit mode*. |

## 2. Search for duplicates

Before drafting, search Jira with a narrow JQL (few fields, at most 25 results):

- `project = {key} AND text ~ "{2–3 keywords}" AND statusCategory != Done`
- The same search by story ID (`US-xxx`) and by requirement (`R-x.y`).
- **Across projects:** the keyword search with `project in ({key}, {related keys})`, plus the related backlogs read in step 0.

If there are matches, show them and ask whether it's a duplicate, an extension of the existing one or something different. A match in a related project can also be a dependency (link it by Jira key) or a shared API (see *Contracts first* in `factory/rules.md`). Don't create until you have an answer.

## 3. Draft with the template

Use the ticket template (`factory/templates/ticket.md`; if missing, `${CLAUDE_PLUGIN_ROOT}/template/factory/templates/ticket.md` or `plugins/dark-factory/template/factory/templates/ticket.md` in https://github.com/EnmanuelVarelaPividori/dark-factory): metadata, Story, Description with example, Acceptance criteria, Stakeholders and Context.

- Every acceptance criterion must be verifiable by looking at the system or a test. Rewrite vague ones ("works fine", "is fast").
- Each criterion defines a single condition.
- Trace to `R-x.y` requirements. If there is none, write why the ticket exists.
- Build the **Context** section. If the project doesn't use a claude.ai Project (`claude.project` is `—`), write `Project: not applicable` and make sure the ticket carries everything. Inside a claude.ai Project, search (`project_search`) for research, decisions or diagrams related to the request. List each doc with its path, what to look at and whether it is required or reference. Summarize in the description or criteria what's essential from each required doc: the runners may not have access to the Project. If nothing is relevant, `Project: not applicable`.
- Classify: core, configuration or client-specific. If a client request pushes client logic into the core, flag it and propose solving it with configuration.
- **Story ID:** `US-<n>` with n = the larger of `ids.next_story` and (the highest number in `02-product-backlog.md` and in Jira titles + 1). References to another project's story use its Jira key.
- **Module:** always fill it; the planning and the parallel runner rely on it.
- **API contract:** if the ticket builds an API others use, or uses one still being built, check that a contract ticket exists (here or in a related project). If not, propose it as a separate ticket, first, and list it in **Dependencies**.
- **Test setup:** if `repo.test_setup` is `—` and no ticket for it exists, propose one for the first sprint or milestone. Otherwise, say in the criteria that the tests extend it.

## 4. Ask what's missing

If something is missing that you can't infer from the docs, ask, in one message and with at most 3 questions. Offer your best proposal for each, so the answer can be "yes". Worth asking: affected role, a real example, a measurable success criterion, a doubtful dependency.

Don't ask what's already in the docs.

## 5. Gate: Definition of Ready

Check the draft against this list and show the result:

- [ ] Story AS A / I WANT / SO THAT
- [ ] Concrete example
- [ ] Verifiable criteria
- [ ] Requirement `R-x.y` or justification
- [ ] Epic and dependencies
- [ ] Size ≤ `rules.max_ticket_size` (SP with story points, working days without estimates). If larger, propose the split before continuing.
- [ ] Type (core / configuration / client)
- [ ] Context section complete (or `not applicable`)
- [ ] API contract defined or listed as a dependency (only when it uses a shared API)
- [ ] No duplicates (this project and `project.related`)

If everything is OK, the ticket gets the `factory:ready` label. If something is missing, it is created without the label and with a comment saying what's missing.

## 6. Capacity and destination

- By default, the ticket goes to the **backlog**, not to work already planned.
- If asked to plan it in right away, check capacity per `work.method`:
  - Scrum: add up the active sprint's SP and compare with `team.size` × `sprint.velocity_per_person`. If it exceeds it, say so and propose what to drop. Adding to the running sprint is a scope change: note it in the comment.
  - Kanban: put it at the right place in the backlog order; In Progress stays within `kanban.wip_in_progress`.
  - Waterfall: adding it to a planned milestone is a scope change: check whether the milestone still fits its date and note it in the comment.

## 7. Show and create

1. Show the full draft (or a summary table if there are several: title, size, priority, requirements, DoR status).
2. If there are more than `rules.batch_confirm` tickets, or any doubt, wait for explicit confirmation.
3. Before creating, fetch the issue type's fields (`getJiraIssueTypeMetaWithFields`).
4. Create with: type, `parent` = epic, priority per `jira.priority_map`, SP (if `work.estimation` = story points), labels and the description in markdown.
5. Answer with the created key and the DoR status. Don't summarize the content again.
6. Set `ids.next_story` to the next free number. If you can't write the repo here, tell the person the value to set.

## Audit mode

Checks existing tickets; it changes nothing until the person confirms each fix.

1. **Scope.** Ask as multiple choice: **Active sprint or current milestone (recommended)** · **Next sprint** · **An epic** · **The whole backlog**. Fetch with a narrow JQL (at most 100 per query): key, summary, status, labels, priority, SP, sprint, epic, links, description.
2. **Per ticket:**
   - Every Definition of Ready item. A ticket with `factory:ready` that fails one is the worst case: the factory would take it.
   - Size over `rules.max_ticket_size`; no **Module**; looks like a log of done work.
3. **Across tickets:**
   - Duplicates, in this project and against `project.related` (as in step 2).
   - ID clashes: one `US-` number on two different stories; numbers at or above `ids.next_story`; a reference to another project's story by `US-` number instead of Jira key.
   - Dependency order: a ticket planned before or with its blocker, a blocker not planned at all, cycles.
   - Contracts: a consumer of a shared API with no contract ticket, or planned before it.
   - Test setup: no setup ticket in the first sprint or milestone; tickets that build their own test data while `repo.test_setup` exists.
   - Capacity of the period vs. the method's limit (as in step 6).
   - Drift: tickets whose story or criteria differ from `02-product-backlog.md`.
4. **Report** in one table — key · problem · proposed fix — with problems that block the factory first. Then offer the fixes in batches of at most `rules.batch_confirm`: **Apply (recommended)** · **Pick some** · **Only report**. Removing `factory:ready` from a ticket that fails the DoR is proposed first.

## Don't

- Create tickets to log work already done.
- Create in batch without showing the draft.
- Set `factory:go`: a person decides that.
- Invent criteria the docs don't support without marking them as a proposal.
