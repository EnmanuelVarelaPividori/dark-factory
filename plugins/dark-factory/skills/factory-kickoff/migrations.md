# Migrations

Used by `factory-kickoff` in *Update* mode. Apply every entry newer than the project's `factory/VERSION`, in order. Show the full list of renames and rewrites before applying, and never commit without confirmation.

Migrations are the only thing allowed to change `factory/project/` on update, and only as described here: rename, rewrite keys, add missing files. Never drop a value.

## Before 0.5.0

If `factory/proyecto/estado.md` is missing, copy only that file from the template (it is renamed in 0.7.0).

## Before 0.6.0

`factory-setup` was merged into `factory-kickoff`. In the Dark Factory block of `CLAUDE.md`, the mention of `dark-factory:factory-setup` goes away (the 0.7.0 block replacement below covers it).

## Before 0.7.0 — everything in English

### 1. Paths (`git mv`, so history is kept)

| Old | New |
|---|---|
| `factory/proyecto/` | `factory/project/` |
| `factory/project/estado.md` | `factory/project/status.md` (rebuilt, see step 4) |
| `factory/project/docs/00-analisis-problema.md` | `factory/project/docs/00-problem-analysis.md` |
| `factory/project/docs/01-analisis-requerimientos.md` | `factory/project/docs/01-requirements.md` |
| `factory/project/docs/03-planificacion-sprints.md` | `factory/project/docs/03-delivery-plan.md` |

`reglas.md`, `ESTRUCTURA.md` and `ARQUITECTURA.md` are generic: the update removes them and adds `rules.md`, `STRUCTURE.md` and `ARCHITECTURE.md`.

### 2. Config keys

Rewrite `factory/project/config.md` from the new template, carrying each value over by key. Values stay as they were (they are the project's); only `COMPLETAR` becomes `TODO`.

| Old | New |
|---|---|
| `proyecto.nombre` | `project.name` |
| `proyecto.objetivo` | `project.goal` |
| `proyecto.fecha_objetivo` | `project.target_date` |
| `reportes.idioma` | `project.language` (ex. `español` → `Spanish`) |
| `jira.sitio` | `jira.site` |
| `jira.cloud_id` | `jira.cloud_id` |
| `jira.proyecto` | `jira.project` |
| `jira.board_id` | `jira.board_id` |
| `jira.tipos` | `jira.issue_types` |
| `jira.campo_sp` | `jira.sp_field` |
| `jira.campo_sprint` | `jira.sprint_field` |
| `jira.prioridad` | `jira.priority_map` |
| `jira.prefijos_titulo` | `jira.title_prefixes` |
| `claude.project` | `claude.project` |
| `equipo.personas` | `team.members` |
| `equipo.cantidad` | `team.size` |
| `equipo.zona_horaria` | `team.timezone` |
| `equipo.hora_daily` | `team.daily_time` |
| `sprint.duracion_semanas` | `sprint.weeks` |
| `sprint.dia_inicio` | `sprint.start_day` |
| `sprint.fecha_referencia` | `sprint.reference_date` |
| `sprint.dias_habiles` | `sprint.working_days` |
| `sprint.velocidad_por_persona` | `sprint.velocity_per_person` |
| `reglas.wip_por_persona` | `rules.wip_per_person` |
| `reglas.sp_max_ticket` | `rules.max_ticket_size` (ex. `5` → `5 SP`) |
| `reglas.lote_confirmacion` | `rules.batch_confirm` |
| `reglas.dias_estancado` | `rules.stale_days` |
| `repo.url` | `repo.url` |
| `repo.rama_base` | `repo.base_branch` |
| `repo.nombre_rama` | `repo.branch_pattern` |
| `repo.commit` | `repo.commit_pattern` |
| `repo.tests` | `repo.tests` |
| `repo.stack` | `repo.stack` |
| `fabrica.disparo` | `factory.trigger` |
| `fabrica.rondas_review` | `factory.review_rounds` |
| `reportes.canales` | `reports.channels` |

If `reportes.idioma` was missing, ask for `project.language`.

New keys, with these values for a project coming from before 0.7.0 (they all used sprints): `work.method` = `scrum`, `work.estimation` = `story points`, `work.review_day` = `—`, `kanban.*` = `—`. Ask only if the person says the team no longer works in sprints.

### 3. `CLAUDE.md` and `AGENTS.md`

Replace the old Dark Factory block (it starts with the comment `Sección genérica de Dark Factory`) with the block from the new template. Leave everything else in the file untouched.

### 4. Status board

1. Create `factory/project/status.md` from the new template.
2. Carry over *Decisiones* → *Decisions* and *Pendientes* → *Pending* as they were.
3. Mark phases 1–3 ✅ when their data is already in the config; phase 4 (Organization) stays open so the kickoff resumes there and writes the setup guides. Setup mode: Full.
4. Copy `factory/project/setup/` from the template.
5. Run *Verify* to fill every row.

### 5. Outside the repo — record on the board

- **claude.ai Project:** the copies of the config and the docs have to be renamed to the new paths (O4, ⏳ for whoever owns the Project, unless you can write to it).
- **Scheduled tasks:** existing prompts keep working, since they point to `factory/jobs/<job>.md`, whose names didn't change. Offer to update their prompt to the English wording.
- **Tickets and PRs already written** keep their Spanish headings and paths: agents read them through the *Legacy names* table in `factory/STRUCTURE.md`. Don't rewrite them.

## Before 0.8.0 — contracts first, parallel work, review queue, planning job

### 1. Config keys

Add the new keys, carrying every existing value over unchanged:

| Key | Value for an existing project |
|---|---|
| `project.related` | Ask: **None** · the detected related projects · type them |
| `ids.next_story` | Highest `US-` number in `02-product-backlog.md` and in Jira titles, + 1 |
| `repo.contracts` | Detected folder, or `—` |
| `repo.test_setup` | Detected setup, or `—` |
| `factory.parallel` | `1` |
| `factory.max_awaiting_human` | `team.size` + 1 |
| `factory.merge_windows` | `—`; offer windows when `team.size` ≤ 3 |

`factory.review_rounds` keeps its value. If it is above 2 and `team.size` ≤ 3, offer 2 in one question: **Lower to 2 (recommended)** · **Keep it**. Never change it silently.

### 2. Extension targets

In `factory/project/extensions/factory-implement.md`, rewrite the target `"2. Pick a single piece of work"` → `"2. Pick the work"`. Show the change before applying it.

### 3. Scheduled tasks

Add the `sprint-planning` row to `factory/project/setup/scheduled-tasks.md`, with **On** = No, and offer it as in phase 4.4. Existing tasks keep working: no job file was renamed.

### 4. Tickets already written

They have no **API contract** line, and may lack **Module**. The runner takes a ticket without **Module** only on its own, so nothing runs in parallel by mistake. Offer `ticket-quality` *Audit mode* on the active sprint or milestone to fill them in; don't rewrite tickets without confirmation.

## Before 0.9.0 — architecture document

Nothing to rename. `factory/project/docs/04-architecture.md` is optional and new:

1. If the repo already has an architecture doc or SAD elsewhere (ex. `docs/architecture.md`), ask: **Move it under the fixed name (recommended)** · **Copy it, keep the original** · **Leave it**.
2. If there is none, offer it once: **Write it now with `architecture-doc`** · **Later**. Never create it without confirmation.

## Before 0.9.1 — model versions (Opus 5.6)

No renames. The version behind each model family is now in *Model versions* in `factory/jobs/README.md`.

1. If the organization has zero data retention, Opus 5.6 may not be available: ask, and use Opus 5.5 in the steps below if so.
2. In `factory/project/setup/scheduled-tasks.md`, add the version to the **Model** column (`Opus` → `Opus 5.6`, `Sonnet` → `Sonnet 5.6`, `Haiku` → `Haiku 5.5`). Keep any model the project chose that differs from the family suggested for that job. Show the change before applying it.
3. The model a task runs on is set in the task itself, not in the repo. For each task that is on, change it if your tool can; otherwise O7 goes back to ⏳ for its owner, with the tasks to change in the note.
