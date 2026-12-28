# Scoop bucket for e

Install the terminal edition of [e](https://github.com/gloridifice/e-agent) on Windows x64 from its stable GitHub Releases:

```powershell
scoop bucket add gloridifice https://github.com/gloridifice/scoop-bucket
scoop install gloridifice/e-agent-tui
e --help
```

The package installs `e` and `e-server` together. It does not install Desktop. Avoid linking duplicate CLI commands from another installation.

Let tasks finish, close both clients and stop `e-server` before upgrading or uninstalling.

```powershell
scoop update
scoop update e-agent-tui
```

Use `scoop uninstall e-agent-tui` to remove the binaries. Configuration and session data live outside the Scoop installation.

The **Refresh stable packages** workflow checks GitHub Latest every six hours and can also be run manually. It checks the digest against `SHA256SUMS` before committing. The update scripts are deployed from [e-agent](https://github.com/gloridifice/e-agent).
