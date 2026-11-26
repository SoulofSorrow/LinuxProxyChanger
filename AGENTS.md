# AGENTS.md

Instructions for AI coding agents working in this repository. Tool-agnostic;
`CLAUDE.md` imports this file.

## Project

LinuxProxyChanger: interactive .NET console application (C#, target
`netcoreapp3.1`, dependency `Newtonsoft.Json` 13.0.1) that switches a Linux
proxy configuration on or off. It pings `ProxyIp`; on success it appends
configured proxy lines to configured files, otherwise it removes them. Runs as
a systemd service inside a `screen` session. License GPL-3.0.

## Read first

1. `docs/README.md` (index).
2. The topic doc for the area you touch:

| Area | Doc |
| --- | --- |
| Structure, control flow, file editing | `docs/architecture.md` |
| `settings.json` keys | `docs/configuration.md` |
| Build, install, systemd service, `Makefile` | `docs/development.md` |

## Commands

```bash
dotnet build LinuxProxyChanger.sln     # build (needs .NET Core 3.1 SDK)
dotnet run                             # run in the repo root (reads ./settings.json)
make help                              # list repo-scaffolding targets
make check-git                         # show current vs. expected git identity
```

No test project, linter config or CI exists in the repository. The `Makefile`
only manages repo scaffolding files and a git hook; it has no build or test
target.

## Definition of done

- `dotnet build LinuxProxyChanger.sln` succeeds (if the SDK is available;
  otherwise say so).
- Affected topic doc in `docs/` updated.
- New file `docs/changes/YYYY-MM-DD-<slug>.md` (template in
  `.claude/skills/document-change/SKILL.md`), listed in `docs/README.md`.
- User-visible behaviour or install steps changed: update `README.md`.

## Hard rules

- `UniquePrefixLine` and `UniqueSuffixLine` mark the block the program owns in
  each target file. `RemoveProxyFromFile()` deletes everything between them.
  Changing their default values in `settings.json` orphans blocks written by
  older versions.
- Keep `Models/Settings.cs` and `settings.json` in sync: property names are the
  JSON keys (Newtonsoft default, case-insensitive).
- The program runs as `root` (`services/LinuxProxyChanger.service`) and runs
  `BashCommandEnable` / `BashCommandDisable` via `BashPath -c`. Never put
  untrusted input into these commands.
- Do not run `make clean` (deletes `.editorconfig`, `.gitignore`,
  `.dockerignore`), `make setup` / `make install-*` (overwrite those files) or
  `make set-git-local` (changes git config) unless the user asks.
- Never commit `.env`, keys or credentials.
- No emojis in code, logs or docs.

## Language

| Artifact | Language |
| --- | --- |
| Code, comments, console output | English |
| `Makefile` messages | German (existing convention) |
| `docs/`, `README.md`, commit messages | English |

Commits: imperative, no tool attribution trailers.

## Project skills

Located in `.claude/skills/<name>/SKILL.md`. Other agents can read them as
step-by-step playbooks.

| Skill | Use for |
| --- | --- |
| `add-setting` | New key in `settings.json` / property in `Models/Settings.cs` |
| `document-change` | Writing the `docs/changes/` record |
