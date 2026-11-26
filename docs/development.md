# Development

## Build and run

| Task | Command |
| --- | --- |
| Build | `dotnet build LinuxProxyChanger.sln` |
| Run locally | `dotnet run` (reads `./settings.json`, edits the files in `Files`) |
| Publish | not defined in the repository |

Requirements: .NET Core 3.1 SDK (`TargetFramework` `netcoreapp3.1`). No test
project exists.

## Install as service (from `README.md`)

1. Install `dotnet-runtime-3.1`.
2. Put the build output into `/opt/Proxy_Changer/` (the unit runs
   `/opt/Proxy_Changer/LinuxProxyChanger` with that working directory).
3. Copy `services/LinuxProxyChanger.service` into the systemd unit directory.
4. `systemctl enable LinuxProxyChanger`, then `systemctl start|stop|status
   LinuxProxyChanger`.
5. Attach to the console: `screen -r LinuxProxyChanger`.

The unit runs as `root` and requires `screen`.

## `Makefile` targets

Repository scaffolding only; messages are German.

| Target | Effect |
| --- | --- |
| `help` | List targets |
| `setup` / `all` | `install-editorconfig`, `install-gitignore`, `install-dockerignore`, `install-hooks` |
| `install-editorconfig`, `install-gitignore`, `install-dockerignore` | Overwrite the file with a generic template |
| `install-hooks` | Write `.git/hooks/pre-commit` that rejects commits from an unexpected git identity |
| `check-git` | Print current and expected git identity |
| `set-git-local` | Set local `user.name` / `user.email` |
| `test-hook` | Run the pre-commit hook |
| `info` | Show which scaffolding files exist |
| `clean` | Delete `.editorconfig`, `.gitignore`, `.dockerignore`, the hook |

## Conventions

- C# 4-space indent (`.editorconfig`, `[*.cs]`).
- XML doc comments (`/// <summary>`) on methods in `Program.cs`.
- Console output through `WriteColor()`; text in `[...]` is coloured.
