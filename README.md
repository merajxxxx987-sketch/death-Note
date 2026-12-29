# Death Note — Anime & Drama Diary

This repository is being initialized from the supplied Expo SDK 54 project archive.

## Planned release: 2.1.0

- Preserve the existing Anime/Drama diary and local saved data.
- Fix detail-screen back navigation with a safe fallback to the Library tab.
- Add a Moviebox-powered Streaming section for movies and series.
- Add title linking from a diary entry to a streaming source.
- Add a native video player, subtitle selection, playback speed, and watch history.
- Keep the Moviebox API base URL configurable for LAN or HTTPS deployments.

## Important integration notes

- The Moviebox API server must be running and reachable from the Android device.
- On a physical phone, do not use `localhost`; use the computer's LAN IP or a deployed HTTPS URL.
- Stream availability depends on the upstream Moviebox service and the API server's current health.
- Android in-place upgrades require the same signing key as the installed APK.

## Source

The initial source import and implementation changes are being prepared from the user-supplied `App-Modify-Tool.zip`.