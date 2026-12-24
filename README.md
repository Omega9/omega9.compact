# Compact

A bar layout with smaller spacing between widgets.

```
yasbc addons install https://github.com/Omega9/omega9.compact
```

It is the default `Bar` with `spacing: 6` instead of 12. Set it as the bar's layout in `config.yaml`:

```yaml
bars:
  primary-bar:
    layout: omega9.compact
```

## Install all omega9 addons at once

`install-all.ps1` installs all 17 `omega9.*` addons from GitHub using `yasbc`. Addon folders that already exist are skipped, so no files are overwritten, and `config.yaml` is not changed.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-all.ps1
```

Or run it directly from GitHub:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/Omega9/omega9.compact/main/install-all.ps1 | iex"
```

To remove all `omega9.*` addons later, run `uninstall-all.ps1`; their folders are moved to the Recycle Bin and `config.yaml` is not changed:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall-all.ps1
```
