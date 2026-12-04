# Farivar Lab Scoop bucket

[Scoop](https://scoop.sh) manifests for Farivar Lab tools.

## Raw MRI Data Explorer

A desktop viewer for Siemens MRI Twix raw data (`.dat`). Source and releases:
[farivarlab/RAWDATA_Viewer](https://github.com/farivarlab/RAWDATA_Viewer).

```powershell
scoop bucket add farivarlab https://github.com/farivarlab/scoop-bucket
scoop install farivarlab/raw-mri-data-explorer
```

This installs the standalone Windows build (no Python required) and adds a
Start-menu shortcut and the `raw-mri-data-explorer` command. Upgrade with
`scoop update raw-mri-data-explorer`; remove with
`scoop uninstall raw-mri-data-explorer`.

Prefer a regular installer? Each
[release](https://github.com/farivarlab/RAWDATA_Viewer/releases/latest) also
has a `…-windows-x64-setup.exe`.

## Maintaining

Each RAWDATA_Viewer release attaches a ready-made `raw-mri-data-explorer.json`
with the new version and hash. Replace `bucket/raw-mri-data-explorer.json` with
it and push; the **Test manifest** workflow installs it with Scoop on Windows.
The manifest's `checkver`/`autoupdate` blocks also let Scoop's `checkver.ps1 -u`
update it from the latest GitHub release.
