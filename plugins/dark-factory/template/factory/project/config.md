---
doc: factory-config
description: Dark Factory configuration for this project. Read by the skills, the scheduled jobs and CLAUDE.md. Written by factory-kickoff; anything unknown stays TODO.
---

# Project configuration

This file is pushed and shared by the whole team. **Never put passwords, tokens, API keys or other secrets here**: only names, IDs and settings.

## Project

| Key | Value | What goes here |
|---|---|---|
| `project.name` | TODO | Project name |
| `project.goal` | TODO | One sentence: what every prioritization is measured against |
| `project.target_date` | TODO | YYYY-MM-DD |
| `project.language` | TODO | Language for everything the agents write for people: tickets, PRs, comments, reports, generated docs and the kickoff interview. Ex. `English`, `Spanish` |
| `project.related` | — | Other Dark Factory projects that share APIs, people or scope with this one: `<Jira key> <repo URL>` each, separated by ` · `. `ticket-quality` and the planning job search their tickets and docs. `—` if none |

## IDs

| Key | Value | What goes here |
|---|---|---|
| `ids.next_story` | TODO | Next free story number (`US-<n>`). Kept by `ticket-quality`: it takes the larger of this and the highest number in `02-product-backlog.md` and in Jira, plus 1, and writes the next one back here |

## Jira

| Key | Value | What goes here |
|---|---|---|
| `jira.site` | TODO | Ex. `mycompany.atlassian.net` |
| `jira.cloud_id` | TODO | Site UUID |
| `jira.project` | TODO | Project key, ex. `ABC` |
| `jira.board_id` | TODO | Board that holds the sprints; `—` if Jira sprints are not used |
| `jira.issue_types` | TODO | IDs of Story / Epic / Task / Bug / Subtask |
| `jira.sp_field` | TODO | Story points field, ex. `customfield_10016` |
| `jira.sprint_field` | TODO | Sprint field, ex. `customfield_10020` |
| `jira.priority_map` | TODO | MUST / SHOULD / COULD → priority id |
| `jira.title_prefixes` | — | Layer prefixes in titles, if used (ex. `[BE]`, `[FE]`) |

## claude.ai Project

| Key | Value | What goes here |
|---|---|---|
| `claude.project` | TODO | Name of the claude.ai Project with the detailed research, or `—` if the project doesn't use one. Tickets cite it in **Context** |

## Team and way of working

| Key | Value | What goes here |
|---|---|---|
| `team.members` | TODO | Jira accounts of the people who develop |
| `team.size` | TODO | Number of people who develop |
| `team.timezone` | TODO | IANA zone, ex. `Europe/Amsterdam` |
| `team.daily_time` | TODO | HH:MM, or `—` if there is no daily (the daily check then runs at 08:40) |
| `work.method` | TODO | `scrum` (sprints), `kanban` (continuous flow) or `waterfall` (phases and milestones in `03-delivery-plan.md`) |
| `work.estimation` | TODO | `story points` or `none` |
| `work.review_day` | TODO | Weekday of the weekly review. Kanban and waterfall; `—` in scrum (derived from the sprint) |

### Scrum (`—` for other methods)

| Key | Value | What goes here |
|---|---|---|
| `sprint.weeks` | — | N. Sets the schedule of the scheduled tasks |
| `sprint.start_day` | — | Weekday each sprint starts on |
| `sprint.reference_date` | — | Start date of any real sprint (anchor for counting cycles) |
| `sprint.working_days` | — | N × 5 |
| `sprint.velocity_per_person` | — | SP per person per sprint. Measured, not wished for; update at every sprint close. Mark `(estimated)` until measured |

### Kanban (`—` for other methods)

| Key | Value | What goes here |
|---|---|---|
| `kanban.wip_in_progress` | — | Max tickets In Progress for the whole team (column limit), or `—` for none |
| `kanban.throughput_per_week` | — | Tickets finished per week. Measured; mark `(estimated)` until measured |

## Rules

| Key | Value | What goes here |
|---|---|---|
| `rules.wip_per_person` | 2 | Tickets In Progress per person |
| `rules.max_ticket_size` | 5 SP | Largest ticket the factory takes: in SP with story points (ex. `5 SP`), in working days without estimates (ex. `3 days`) |
| `rules.batch_confirm` | 5 | Tickets per batch that require confirmation before creating |
| `rules.stale_days` | TODO | Working days without change = stale. Scrum: `max(2, N + 1)`; kanban and waterfall: `3` |

## Repo

| Key | Value | What goes here |
|---|---|---|
| `repo.url` | TODO | Repo URL |
| `repo.base_branch` | TODO | Branch PRs go to |
| `repo.branch_pattern` | TODO | Ex. `{jira_key}-{slug}` |
| `repo.commit_pattern` | TODO | Ex. `{jira_key}: {summary}` |
| `repo.tests` | TODO | Test commands (the same ones CI runs) |
| `repo.stack` | TODO | What the implementer needs to know: language, framework, folders with own code, what is out of scope, preferences (ex. libraries before custom code) |
| `repo.contracts` | — | Folder and format of the API contracts this repo defines or consumes (ex. `contracts/`, OpenAPI). `—` if it neither publishes nor consumes APIs shared with other tickets or projects |
| `repo.test_setup` | — | Where the shared test setup lives: test dataset, isolation tests, CI combinations. Every ticket extends it instead of building its own. `—` until it exists |

## Factory and reports

| Key | Value | What goes here |
|---|---|---|
| `factory.trigger` | A | A: label + scheduled task · B: automation |
| `factory.review_rounds` | 2 | Max review rounds before `factory:needs-human` |
| `factory.parallel` | 1 | Tickets the implement runner works at the same time. Only independent ones: no dependency between them and a different **Module**. Raise it once human review keeps up |
| `factory.max_awaiting_human` | 3 | Approved factory PRs waiting for a person. At this number the implement runner still fixes findings but starts no new ticket. Default `team.size` + 1 |
| `factory.merge_windows` | — | Times of day people review and merge factory PRs, ex. `11:30, 16:30`. The daily check lists what waits for them. `—` for no fixed windows |
| `reports.channels` | push + email | push, email, Jira comment |

## Custom

Values used only by this project's extensions and flows (`factory/EXTENDING.md`). At most 20.

| Key | Value | What goes here |
|---|---|---|
