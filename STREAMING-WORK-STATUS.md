# Death Note Streaming Development Status

This branch tracks implementation status and preservation requirements. The complete working source archive is maintained separately as a project artifact; this document is not the application source tree.

## Preserved requirements
- Keep the existing diary storage key `@anime_diary_entries_v1`.
- Keep the existing diary functionality and saved data intact.
- Keep AniCast reference assets separate under `reference-materials/anicast/` (see the reference branch for its README/checksum notes).
- Do not overwrite an existing installed app with an APK signed by a different certificate.

## Implemented in the current working source archive
- Streaming tab, Moviebox API home/search and Movies/Series/Anime category filtering.
- Configurable API base URL saved locally.
- Title details, episode selection, stream quality selection.
- Expo Video player route and watch-history persistence.
- Guarded detail-screen Back navigation.

## Not yet verified / remaining
- `expo-video` has been added to the mobile package manifest, but the pnpm lockfile must be regenerated on a network-enabled runner.
- Full dependency installation and TypeScript typecheck have not run in this environment.
- Moviebox API endpoint response shapes, stream headers and subtitles need live-server validation.
- Subtitle rendering and offline download management remain unfinished.
- No new Android APK has been built or runtime-tested.
- Original release signing credentials are not present. The source notes indicate signing-certificate mismatch between older APKs; do not uninstall the existing app or attempt an in-place upgrade without original signing credentials.

The source archive contains the actual code changes and a copy of the AniCast reference pack in a separate folder.