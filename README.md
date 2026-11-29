# Terraria Cloud Launcher

Windows client for Terraria + tModLoader with a shared world stored in Google Drive.

## Current client release

- Version: **2026.11.29.24**
- Update manifest: https://raw.githubusercontent.com/SMisha2/terraria/main/updates/latest.json
- Release payload: https://github.com/SMisha2/terraria/tree/main/updates/2026.11.29.24

At startup, `Terraria_Launcher.bat` runs `LauncherUpdater.ps1`. The updater checks the manifest, verifies the downloaded file sizes and SHA-256 hashes, makes rollback copies, and applies client-code updates. Players do not need Git or a GitHub account.

## Publishing a client update

Upload a new `TerrariaCloud.ps1` and `launcher-version.txt` into `updates/<version>/`, then update `updates/latest.json` with the new version, raw GitHub URL, size and SHA-256. Full instructions are in [PUBLISH_UPDATE_RU.txt](PUBLISH_UPDATE_RU.txt).

## Important

- Never commit `config/config.json`, API keys, or other secrets.
- The updater preserves config, worlds, mod profiles, backups, pending snapshots and logs.
- The BAT and `LauncherUpdater.ps1` are bootstrap files; changing them requires distributing a new full ZIP once.
- `Code.gs` runs on Google Apps Script. Changes to the server API must be manually deployed by the owner; client auto-update cannot redeploy an Apps Script project.
- SHA-256 verifies integrity against the manifest but is not a digital signature. Keep write access to this public repository restricted and enable two-factor authentication.
