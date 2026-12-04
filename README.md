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

Publishing a RAWDATA_Viewer release updates `bucket/raw-mri-data-explorer.json` automatically: its
[Update package managers](https://github.com/farivarlab/RAWDATA_Viewer/actions/workflows/update-packages.yml)
workflow pushes the release's rendered file here, and the **Test manifest** workflow
then installs the new version to check it. To update by hand, replace the file
with the one attached to the release and push.
