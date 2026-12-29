# Unified Diary + Streaming App — Implementation Plan

## Goal

Extend the existing Death Note Anime & Drama Diary (Expo SDK 54 / React Native 0.81 / Expo Router 6) into one Android app that preserves the diary and adds an integrated streaming catalogue and player.

The supplied Anicast APK is a compiled Flutter application. Its screenshots are used only as visual/product references; its compiled implementation is not treated as source code. The integration will use the documented Moviebox-API endpoints supplied by the owner and a normal, replaceable player implementation.

## Existing app constraints

- Keep the existing package name: `com.animedramamaster.diary`.
- Keep the existing local AsyncStorage key: `@anime_diary_entries_v1`.
- Keep current diary fields and CRUD behaviour.
- Make new diary fields optional/backward-compatible and normalize old saved entries during hydration.
- Do not include APKs, generated build output, caches, private credentials, or signing keys in Git.
- Do not use the debug keystore as a production release identity.
- A safe upgrade requires the same signing certificate as the currently installed APK. The supplied source archive includes a debug keystore and a project note that the older v1 and locally built v2 certificates differ; this must be resolved with the original signing credentials through a secure credential flow before promising an in-place upgrade.

## Product layout

### Primary navigation

Retain the existing Diary Library, Add, Quick Index, and Stats features. Add a Streaming destination as a separate tab/section. On compact screens, use an adaptive tab layout or a secondary route rather than making existing actions inaccessible.

### Streaming home

Use the supplied Anicast screenshots as design references for:
- Featured/hero carousel
- Continue Watching
- Trending and latest feeds
- Movie and TV series shelves
- Anime shelves when the API returns anime-labelled results
- Search, suggestions, and category/filter views
- Saved streaming list and watch history

Do not assume that the API has a dedicated Anime endpoint. Initially, anime is a catalogue filter over returned Moviebox metadata/search results; expose it only when the API actually returns suitable items.

### Diary-to-streaming linking

Add an optional source reference to a diary entry:
- Moviebox subject ID
- linked content kind (movie or series)
- optional display title/poster snapshot

Keep this separate from the user's diary watch status, rating, review, and notes. The existing Watching status must not be silently repurposed as a Play button. Add a clear Play action when a source is linked, and a Link/Search action otherwise.

## API integration

Configure the API base URL via `EXPO_PUBLIC_MOVIEBOX_API_BASE_URL`; never hard-code a developer's localhost address.

For a physical Android device, the base URL must use the computer's reachable LAN address (for example `http://192.168.x.x:8000`) or an HTTPS deployment. `localhost` on the phone refers to the phone itself.

Initial endpoint mapping:
- `GET /home`: featured banners and home shelves
- `GET /search?q={query}&page={page}`: catalogue search; extract `subject_id`
- `GET /search/suggest?q={query}`: autocomplete
- `GET /movies?page={page}`: movie catalogue
- `GET /tv-series?page={page}`: series catalogue
- `GET /detail/{subject_id}`: title metadata
- `GET /episodes/{subject_id}`: season and episode metadata
- `GET /api/stream/{subject_id}?se={season}&ep={episode}`: stream variants
- `GET /api/stream/{subject_id}/captions?se={season}&ep={episode}&stream_id={streamId}`: captions

The endpoint list does not include authoritative response schemas. Implement a typed transport layer and response normalizers only after capturing real API responses. Do not invent field names, stream IDs, or quality URLs. Show clear empty/error states when upstream data is unavailable.

## Player

Use a maintained Expo-compatible native video component (evaluate Expo Video for SDK 54) rather than embedding a proprietary player. Support only controls and tracks actually supplied by the API:
- play/pause, seek, fullscreen
- available quality/stream selection
- subtitle selection when a supported caption URL/format is returned
- playback speed where supported
- episode navigation for series
- watch progress/history persisted locally

Treat stream and caption URLs as untrusted remote inputs: allow only expected HTTP(S) URLs and never execute downloaded content.

## Implementation phases

1. **Baseline and navigation safety**
   - Import the clean source project (exclude caches, generated artifacts, APKs, and secrets).
   - Fix the detail-screen back button: use router history when available and a safe Library fallback when no prior route exists.
   - Verify Android hardware/system back behaviour and normal entry navigation.

2. **API contract validation**
   - Start the FastAPI service using the supplied Uvicorn command.
   - Capture representative JSON for /home, /search, /detail, /episodes, /api/stream, and /captions.
   - Record response fixtures and implement normalizers against observed data.

3. **Streaming catalogue**
   - Add API configuration, typed models, API client, loading/error/empty states, search and catalogue shelves.
   - Add details and season/episode selection.

4. **Playback**
   - Add the Expo-compatible player and quality/caption controls.
   - Persist playback progress and resume history.

5. **Diary linking and integration**
   - Add backward-compatible source linking to DiaryEntry.
   - Add Play/Link actions on the existing detail screen.
   - Preserve existing local data and diary functions.

6. **Validation and release**
   - Run TypeScript checks and Android release build.
   - Test navigation, API failure states, playback, and existing diary CRUD.
   - Verify signing-certificate continuity before distributing an update APK.

## Acceptance criteria

- Existing diary entries load unchanged after update.
- Detail back button returns to the previous screen; if there is no history, it returns to the Library instead of closing the app.
- Streaming catalogue works against a reachable API base URL and reports unavailable API responses clearly.
- A diary entry can be linked to a streaming subject and played without changing diary metadata.
- Series episodes, captions, and quality choices are based on actual API responses.
- No claim of in-place upgrade compatibility is made until signing certificate equality is verified.
