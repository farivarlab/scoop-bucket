# Farivar Lab Scoop bucket

[Scoop](https://scoop.sh) manifests for Farivar Lab tools.

## Erebix

Erebix (formerly Raw MRI Data Explorer) is a desktop viewer for Siemens MRI
Twix raw data (`.dat`). Source and releases:
[farivarlab/RAWDATA_Viewer](https://github.com/farivarlab/RAWDATA_Viewer).

```powershell
scoop bucket add farivarlab https://github.com/farivarlab/scoop-bucket
scoop install farivarlab/erebix
```

This installs the standalone Windows build (no Python required) and adds a
Start-menu shortcut and the `erebix` command. Upgrade with
`scoop update erebix`; remove with `scoop uninstall erebix`.

Installed as `raw-mri-data-explorer` before the rename? That package name still
receives the same updates (`scoop update raw-mri-data-explorer`). To switch to
the new name:

```powershell
scoop uninstall raw-mri-data-explorer
scoop install farivarlab/erebix
```

Prefer a regular installer? Each
[release](https://github.com/farivarlab/RAWDATA_Viewer/releases/latest) also
has an `Erebix-…-windows-x64-setup.exe`.

## Maintaining

Publishing a RAWDATA_Viewer release updates `bucket/erebix.json` and
`bucket/raw-mri-data-explorer.json` automatically: its
[Update package managers](https://github.com/farivarlab/RAWDATA_Viewer/actions/workflows/update-packages.yml)
workflow pushes the release's rendered files here, and the **Test manifest** workflow
then installs every manifest to check it. To update by hand, replace the files
with the ones attached to the release and push.
