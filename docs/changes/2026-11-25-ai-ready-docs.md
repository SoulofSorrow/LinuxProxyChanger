---
date: 2026-11-25
type: docs
scope: docs, agent tooling
files: [AGENTS.md, CLAUDE.md, .claude/settings.json, .claude/skills/add-setting/SKILL.md, .claude/skills/document-change/SKILL.md, docs/README.md, docs/architecture.md, docs/configuration.md, docs/development.md, docs/changes/2026-11-25-ai-ready-docs.md, README.md]
breaking: false
---
# Agent-ready documentation and project skills

## Context

- The repository had no `docs/` folder and no instructions for AI coding
  agents. Knowledge lived in `README.md` and `Program.cs`.
- Goal: an agent can find the control flow, configuration keys and safe
  commands without reading the whole codebase.

## Change

- `docs/README.md`: index of docs and change records, maintenance rules.
- `docs/architecture.md`: file map, control flow, key menu, file block
  editing, invariants.
- `docs/configuration.md`: every `settings.json` key.
- `docs/development.md`: build, service install, `Makefile` targets,
  conventions.
- `AGENTS.md`: agent instructions (read order, commands, definition of done,
  hard rules, language table, skill list).
- `CLAUDE.md`: imports `AGENTS.md`, Claude Code notes.
- `.claude/settings.json`: allows `dotnet build`, `make help|check-git|info`;
  asks before `make clean|setup|all|install-*|set-git-local` and `git push`;
  denies reading `.env`, `*.pem`, `*.key`.
- `.claude/skills/`: `add-setting`, `document-change`.
- `README.md`: "Documentation" section linking `docs/` and `AGENTS.md`.

## Decisions

- `AGENTS.md` is canonical, `CLAUDE.md` only imports it: one source for all
  agents.
- No `release` or deploy skill: the repository defines no release or deploy
  automation.
- `.dockerignore` not changed: the repository builds no Docker image.

## Usage / Verification

```bash
python3 -m json.tool .claude/settings.json
dotnet build LinuxProxyChanger.sln
```

## Follow-ups

- Missing standard files: `CHANGELOG.md`, `CONTRIBUTING.md`,
  `.pre-commit-config.yaml`, `README.de.md`.
- `Makefile` has no build, test or tag targets.
- `README.md` badges point to GitHub Actions workflows that are not in the
  repository; `README.md` mentions a `Proxy_Changer` directory and
  `LinuxProxyChanger.service` without the `services/` path.
- `settings.json` contains a developer's local Windows path in `Files[0].Path`.
- `netcoreapp3.1` is out of support.
- `CallOnNetworkchange: true` does not subscribe the network change event at
  startup (see `docs/architecture.md`).
