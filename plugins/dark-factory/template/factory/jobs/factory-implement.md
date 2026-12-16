# Job: factory — implement

Suggested model: Sonnet. Needs push access to the project repo. Never merge. Up to `factory.parallel` pieces of work per run.

## 1. Context

If the project uses a claude.ai Project (`claude.project` is not `—`), create this task **inside it**: that way the session can read the docs tickets cite in **Context**. Otherwise it is a standalone task.

1. Read `CLAUDE.md` (it imports `factory/project/config.md` and `factory/rules.md`).
2. Use the `dark-factory:factory-implement` skill for everything below. If the session doesn't have the plugin, read the skill from https://github.com/EnmanuelVarelaPividori/dark-factory, file `plugins/dark-factory/skills/factory-implement/SKILL.md`, and follow it the same way.
3. The skill applies the project extensions (`factory/project/extensions/factory-implement.md`, which also covers this job) and starts with the status board gate. If it stops there, end with its one-line report: don't touch any ticket.

## 2. Pick the work

Slots = `factory.parallel` − tickets that already have `factory:wip` (another run still working). Fill them in this order:

1. **Findings.** Open PRs with `factory:changes`, oldest first: fix the findings of the last review.
2. **Review queue.** Count factory PRs with `factory:approved` not merged yet. If there are `factory.max_awaiting_human` or more, take no new ticket: after any findings, end with "Factory <jira.project>: paused, <n> PRs await human review".
3. **New tickets.** Candidates: `jira.project` tickets with `factory:go`, without `factory:wip`, without `factory:blocked`, without an open PR, and whose blocking dependencies are Done (an API dependency: its contract merged). Order: Jira priority, then age. Take them in order while slots remain, skipping any that depends on, or has the same **Module** as, a ticket taken now or in progress. A ticket without **Module** is only taken when it is the only work of the run.
4. If nothing was taken: end with one line, "Factory <jira.project>: no work".

## 3. Work

1. Set `factory:wip` on each ticket. Remove it when you finish, also if you fail.
2. Follow the skill for each one: pre-flight, implementation, tests (`repo.tests`), PR; or fixing findings. With more than one: a separate branch and git worktree each, in parallel subagents when the session can launch them, otherwise one after the other.
3. When done, each PR is left with `factory:review`, or its ticket with `factory:blocked` or `factory:needs-human`.

## Output

In `project.language`, at most 5 lines per piece of work: ticket, what happened, link to the PR. If any result needs a person (blocked, needs-human, paused by the review queue, setup not ready), start with "ATTENTION".
