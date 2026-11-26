# Configuration (`settings.json`)

Read once at startup from `settings.json` in the working directory
(`Main()` in `Program.cs`). Model: `Models/Settings.cs`,
`Models/FileSettings.cs`. No environment variables are used.

| Key | Type | Repo default | Effect |
| --- | --- | --- | --- |
| `CallOnNetworkchange` | bool | `false` | Shown in the menu; key `1` toggles it and the network change subscription (in memory only) |
| `NetworkChangeAdapter` | string | `enp031f6` | Adapter `Id` checked in `AddressChangedCallback()` |
| `SetProxyOnStartUp` | bool | `true` | Enable/disable proxy once at startup based on the ping |
| `UniquePrefixLine` | string | `### Created by LinuxProxyChanger` | Start marker of the managed block |
| `UniqueSuffixLine` | string | `### End of LinuxProxyChanger` | End marker of the managed block |
| `BashPath` | string | `/bin/bash` | Shell used by `ConfirmProxy()` |
| `BashCommandEnable` | string | `source /etc/enviroment` | Command run after enabling |
| `BashCommandDisable` | string | `proxy_http=\nproxys_http=\nproxy_ftp=` | Command run after disabling |
| `ProxyIp` | string | `192.168.0.1` | Host pinged to detect the network; empty shows a warning and skips the ping |
| `Timeout` | int | `5` | Ping timeout in milliseconds (`Ping.Send` timeout argument) |
| `Files` | list of `{Path, Proxy}` | one sample entry | Target files and the lines to insert |

Notes:

- The committed `Files[0].Path` is a developer's Windows path; it must be
  replaced on a real system.
- `BashCommandEnable` default references `/etc/enviroment` (spelling as in the
  file).
