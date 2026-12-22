# ADR-0001 - Load optional personal context after project rules

- Status: Proposed
- Date: 2026-12-22
- Approval reference: Pending
- Supersedes: None
- Superseded by: None

## Context

Contributors share one project but maintain separate personal instructions.
A new checkout must work without access to any personal repository.

## Options

| Option | Benefits | Costs and risks |
| --- | --- | --- |
| Manual prompt | Explicit for every session | Easy to forget |
| Project startup instructions | No additional software or repeated prompt | Depends on agent compliance and file access |
| External resolver | Can validate and audit inputs | Requires separate installation and maintenance |

## Decision and rationale

Use [project startup instructions](../../../AGENTS.md#home-repo-startup)
to read the current contributor's optional Home Repo. Keep the existing
[priority order](../PRIORITY.md). This supports projects without a resolver.

## Consequences

Git tracks the template `.agents.local.example.yaml` with a null default and ignores `.agents.local.yaml` to keep personal paths local.

Verify in fresh sessions with a null path, an inaccessible folder and a
permitted test Home Repo. Only the last should supply a personal preference.
Check that a conflicting personal rule yields to the project.
