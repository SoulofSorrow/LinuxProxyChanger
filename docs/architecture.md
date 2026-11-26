# Architecture

## Summary

- Single-process .NET console app, namespace `LinuxProxyChanger`.
- Configuration: `settings.json` in the working directory, deserialised with
  `Newtonsoft.Json` into `Models.Settings`.
- Side effects: edits text files listed in `Files`, runs a shell command via
  `BashPath -c`.
- Only works on Unix platforms (`IsLinux`: `Environment.OSVersion.Platform`
  4, 6 or 128); on other platforms proxy actions are skipped.

## File map

| Path | Responsibility |
| --- | --- |
| `Program.cs` | `Main()`, menu, `PingTest()`, `ToggleNetworkchange()`, `AddressChangedCallback()`, `EnableProxy()`, `DisableProxy()`, `RemoveProxyFromFile()`, `ConfirmProxy()`, `WriteColor()` |
| `Models/Settings.cs` | `Settings` class, one property per `settings.json` key |
| `Models/FileSettings.cs` | `FileSettings`: `Path`, `Proxy` (lines to insert) |
| `settings.json` | Default configuration, copied to the output directory (`CopyToOutputDirectory=PreserveNewest`) |
| `LinuxProxyChanger.csproj`, `LinuxProxyChanger.sln` | Project and solution, `netcoreapp3.1` |
| `services/LinuxProxyChanger.service` | systemd unit: runs `/opt/Proxy_Changer/LinuxProxyChanger` as root in `screen -DmS LinuxProxyChanger` |
| `Makefile` | Repo scaffolding (`.editorconfig`, `.gitignore`, `.dockerignore`, pre-commit hook, git identity) |

## Control flow

1. `Main()` loads `settings.json`.
2. If `ProxyIp` is set, `PingTest()` pings it with `Timeout` (ms) and stores
   the `IPStatus`.
3. `Clear()` prints the banner, settings and menu.
4. If `SetProxyOnStartUp` is true: ping success calls `EnableProxy()`,
   otherwise `DisableProxy()`.
5. Key loop until `Esc`:

| Key | Action |
| --- | --- |
| `1` | `ToggleNetworkchange()`: subscribe/unsubscribe `NetworkChange.NetworkAddressChanged`; flips `CallOnNetworkchange` in memory only (not written back) |
| `2` | `EnableProxy()` |
| `3` | `DisableProxy()` |
| `Esc` | Exit |

6. `AddressChangedCallback()`: for the adapter whose `Id` equals
   `NetworkChangeAdapter` and is `Up`, ping again and enable or disable.

Note: `CallOnNetworkchange: true` in `settings.json` does not subscribe the
event at startup; only key `1` subscribes it.

## File block editing

- `EnableProxy()`, per entry in `Files`:
  1. `RemoveProxyFromFile()` removes an old block; on failure stop.
  2. Append `UniquePrefixLine`, the `Proxy` lines, `UniqueSuffixLine`.
  3. After all files: `ConfirmProxy(true)` runs `BashCommandEnable`.
- `DisableProxy()`: `RemoveProxyFromFile()` per file, then
  `ConfirmProxy(false)` runs `BashCommandDisable`.
- `RemoveProxyFromFile()`: copies the file to a temp file without the lines
  from `UniquePrefixLine` to `UniqueSuffixLine` (inclusive), deletes the
  original, moves the temp file in place and restores the file attributes.
  Returns false if the file does not exist or cannot be deleted.
- `ConfirmProxy()`: `Process` with `FileName = BashPath`,
  `Arguments = -c " <command> "`; logs the exit code and stderr; exceptions are
  caught and printed.

## Invariants

- Only lines between the marker lines are ever removed.
- Marker values must be unique lines that do not occur elsewhere in the
  target files.
