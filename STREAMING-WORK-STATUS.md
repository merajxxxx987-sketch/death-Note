# Death Note Streaming Development Status

The full working application source is currently maintained in a local project workspace. This GitHub branch is a status/documentation branch and does not yet contain the complete application source tree.

## Current project decisions
- App package remains `com.animedramamaster.diary`.
- The existing diary experience should remain available, but preserving old local diary records is not a release requirement.
- A new signing identity is acceptable; do not promise an in-place update over an older signed installation.
- AniCast files are reference material only and must remain separate under `reference-materials/anicast/`.
- Subtitles are deferred. Offline downloads are deferred unless they can be added with low complexity and reliable storage handling.

## Implemented in the local source workspace
- Streaming tab with Moviebox home, search, and Movies / Series / Anime catalogue browsing.
- Configurable API base URL stored locally.
- Detail screen, season / episode selection, stream quality selection, and Expo Video player route.
- Watch-history persistence and Continue Watching.
- Guarded detail-screen Back navigation.
- Server settings include a connection test for the API `/health` endpoint and optional `/providers` information.
- Health-check validation rejects unrelated or empty JSON responses rather than reporting a false connection success.
- Continue Watching resolves a fresh stream URL before resuming, since upstream CDN links can expire.
- Detail lookup fallback from slug to subject ID now normalizes the fallback payload instead of returning the raw API envelope.
- Focused tests cover both current and legacy stream response shapes, search slug mapping, and detail fallback.

## Latest local verification
- Focused Moviebox API tests: 9/9 passed (health success/failure, HTTP error, invalid URL, nested season parsing, MP4 proxy mapping, search mapping, legacy streams/headers, and detail fallback).
- TypeScript syntax transpilation: 31 source files checked, 0 syntax errors.
- `git diff --check`: passed.
- Latest local commit: `c48ff5e Fix detail fallback normalization and expand API tests`.

## Remaining blockers / unverified work
- `expo-video` is declared in `artifacts/mobile/package.json`, but the workspace pnpm lockfile has not been regenerated. Corepack could not reach the npm registry in the current environment.
- Full dependency installation and TypeScript semantic typecheck have not run.
- No live Moviebox server was available; health, providers, catalogue, detail, stream resolution, and playback are not end-to-end verified.
- No Android APK has been built or tested on a device.
- The complete application source tree has not yet been pushed to this GitHub repository. Do not treat this status branch as the app source.
- No APK should be distributed until lockfile, dependency, typecheck, build, live API, and playback checks pass.

## API dependency
The integration targets the documented REST contract of `faisaljs/Moviebox-API`. It is unofficial and depends on Moviebox upstream providers remaining reachable. Provider failover does not guarantee availability.
