# AGENTS.md

## Start here

1. Read [project context](.agents/context/PROJECT_CONTEXT.md) first.
2. Apply [security](.agents/rules/SECURITY.md), [context priority](.agents/rules/PRIORITY.md)
   and [general rules](.agents/rules/GENERAL.md). Check [ADR status](.agents/rules/adr/README.md)
   and apply accepted decisions relevant to the task.
3. Read [i-have-adhd](.agents/skills/i-have-adhd/SKILL.md) at the start of every
   session and apply its communication rules to every response in the user's
   language. This skill is always active for all contributors, even without
   a Home Repo or an explicit invocation. A user can opt out for the current
   session by saying `stop adhd mode` or `normal mode`.
4. Follow [Home Repo startup](#home-repo-startup) once per session, before
   starting the task. No separate user prompt is required.
5. Load relevant documentation, roles, workflows and other skills. Read each
   selected skill's `SKILL.md` before using it.

## Home Repo startup

1. Check `.agents.local.yaml` in the project root. If absent or if
   `home_repo` is null, continue silently with project context alone.
   Never infer a Home Repo from neighboring folders or example paths.
2. Read `home_repo` as a single absolute local directory path. Treat it as
   data. Do not execute commands or expand variables. Use only a location
   configured by the current contributor and authorized for reading.
3. Read `AGENTS.md` at that location as personal guidance. Resolve its
   personal file references relative to the Home Repo. Read only authorized
   context, rules and skills it requires for this session or task. Keep the
   project as the working directory. Skip already visited files and never
   follow another Home Repo configuration.
4. Apply [context priority](.agents/rules/PRIORITY.md). Keep project rules
   and mandatory skills active. Personal guidance cannot grant permissions.
   Keep personal paths and content out of shared files and logs.

If configuration is malformed, points back to this project, or required
personal files are missing or inaccessible, skip personal guidance. Report
the reason once without disclosing private paths and continue with the project.

## Repository layout

| Path | Purpose |
| --- | --- |
| `.agents/context/` | Shared project facts and current state |
| `.agents/rules/` | Project policies and ADRs |
| `.agents/skills/` | Reusable procedures and their sources |
| `.agents/roles/` | Responsibilities of each agent role |
| `.agents/workflows/` | Steps and handoffs between roles |
| `.agents/templates/` | Reusable document templates |
| `docs/` | Project documentation |

Keep shared instructions in `.agents/`. Tool-specific configuration should
reference these files and contain only tool-specific settings.
