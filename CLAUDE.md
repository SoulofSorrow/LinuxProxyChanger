@AGENTS.md

## Claude Code specifics

- Project skills live in `.claude/skills/`. Invoke the matching skill before
  starting a task it covers.
- `.claude/settings.json` allows `dotnet build` and the read-only `make`
  targets, asks before targets that overwrite files or change git config.
