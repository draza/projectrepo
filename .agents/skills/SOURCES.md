# Skill sources

Third-party skills copied into this repo. Review a skill fully before adding it.

| Skill | Source | Commit | License | Added | Notes |
|-------|--------|--------|---------|-------|-------|
| i-have-adhd | https://github.com/ayghri/i-have-adhd (`skills/i-have-adhd/SKILL.md`) | 658a9d0 | MIT | 2026-12-12 | Always-on via AGENTS.md / CLAUDE.md. Instructions only, no scripts. |
| prompt-master | https://github.com/nidhinjs/prompt-master (`SKILL.md`, `references/`, `LICENSE`) | b9f82f6 (v1.8.2) | MIT | 2026-12-12 | On demand only. Instructions only, no scripts. |
| unslop | https://github.com/heydamir/unslop (`skills/unslop/` + `LICENSE`) | 896748a | CC-BY-4.0 (credit Damir Sokolovsky, @heydamir) | 2026-12-12 | On demand only. Has Node scripts (snapshot/story video: Playwright, ffmpeg); reviewed, local only. |

## Installed externally (not vendored)

Large skill suites with their own tooling. Installed per machine by their own
installer or plugin manager, not copied into this repo.

| Skill suite | Source | License | Added | Install (Windows) | Update |
|-------------|--------|---------|-------|-------------------|--------|
| Understand Anything (`/understand`, `-dashboard`, `-chat`, `-diff`, `-explain`, `-onboard`, `-domain`) | https://github.com/Egonex-AI/Understand-Anything | MIT | 2026-12-12 | Claude Code: `/plugin marketplace add Egonex-AI/Understand-Anything`, `/plugin install understand-anything`. Codex: `install.ps1 codex` (clones to `%USERPROFILE%\.understand-anything\repo`, links into `~\.agents\skills`). Cursor: Settings → Plugins. | Claude Code: plugin manager. Codex: `& "$HOME/.understand-anything/repo/install.ps1" -Update` |

Notes for Understand Anything:
- Needs Node.js 18+. First run on a large codebase uses many tokens; later runs are incremental.
- Source code is sent to the configured LLM provider during analysis. Check NDA before running on client code.
- Output goes to `.ua/` in the analyzed project. Commit it except `.ua/intermediate/` and `.ua/diff-overlay.json`.

## Update

Download the file again from the source, review the diff and update the commit here.
