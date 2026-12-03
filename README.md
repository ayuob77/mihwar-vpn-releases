# Mihwar VPN — public releases repo

This folder is the **public** distribution repo for Mihwar VPN. It contains
ONLY the release APK and `version.json` — no source code, no signing key,
no passwords, no backend code.

## Contents

- `mihwar-vpn-v1.0.0-release.apk` — signed release APK, v1.0.0 (53.9 MB)
- `version.json` — latest version info read by the app's update checker

## Publish it

Create a **public** GitHub repo (proposed name `mihwar-vpn-releases`, owner
`mihwarlabs`) and push exactly these files:

```bash
cd releases-public
git init
git add mihwar-vpn-v1.0.0-release.apk version.json README.md
git commit -m "Mihwar VPN v1.0.0"
git remote add origin https://github.com/mihwarlabs/mihwar-vpn-releases.git
git push -u origin main
```

The app reads
`https://raw.githubusercontent.com/mihwarlabs/mihwar-vpn-releases/main/version.json`
(`AppConfig.versionJsonUrl`) and the landing page + the Worker's download
counter point at `https://api.mihwarlabs.com/api/download?version=1.0.0`,
which redirects to the GitHub release asset. If the repo owner/name differ,
update `AppConfig.releasesRepo` in the app and `apk_url` in the Worker's
`settings` seed (`backend/migrations/0001_init.sql`).

## New release checklist

1. Build the signed APK/AAB (`flutter build apk --release`).
2. Copy the APK here as `mihwar-vpn-vX.Y.Z-release.apk`.
3. Update `version.json` (`latest_version`, `version_code`, `apk_sha256`,
   `apk_size_bytes`, `notes`) — the old APK file can stay or be removed.
4. Update the Worker's `settings` (`latest_version`, `latest_version_code`,
   `apk_url`) via the admin dashboard or the bot's `/setapk`.
5. Commit + push. The app checks once a day and offers the update.

## NEVER put here

Source code, `mihwar-vpn-release.jks`, `key.properties`, `CREDENTIALS.txt`,
backend code, or the Telegram bot token. Those live only in the PRIVATE repo
`mihwar-vpn-app-source`.
