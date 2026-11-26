---
name: add-setting
description: Add a new configuration key to LinuxProxyChanger (settings.json plus Models/Settings.cs). Use when a feature needs a configurable value.
---

# Add a setting

Background: `docs/configuration.md`, `docs/architecture.md`.

## Steps

1. **Property** in `Models/Settings.cs` (per-file options go into
   `Models/FileSettings.cs`): PascalCase name, public `get; set;`. The name is
   the JSON key.
2. **Default** in `settings.json` with a safe value. A missing key
   deserialises to the type default (`null`, `false`, `0`); handle that in
   code.
3. **Usage** in `Program.cs` through the static `settings` field. Show the
   value in `Clear()` if it affects behaviour the user should see.
4. **Error handling**: file and process calls report problems with
   `WriteColor(..., ConsoleColor.DarkRed)` and never crash the key loop.
5. **Docs**: row in `docs/configuration.md`; update `docs/architecture.md` if
   control flow changed.
6. Build: `dotnet build LinuxProxyChanger.sln` (report if the SDK is missing).
7. Then the `document-change` skill.

## Rules

- No real credentials or proxy passwords in `settings.json`; placeholders
  only.
- Do not change the defaults of `UniquePrefixLine` / `UniqueSuffixLine`
  without a migration note: existing blocks would no longer be removed.
