# Changelog — शिष्यता रोडमेप (Shishyata Roadmap)

All notable changes to the APK. Content-only updates (text/audio/video)
are **not** listed here — they ship through the GitHub `manifest.json`
pipeline and never touch the APK.

---

## Content releases

- 2026-12-05 · **audio** `a.study-of-god.theophany` → GitHub Releases + archive.org (6.7 MB) · `a.study-of-god.theophany.m4a`
- 2026-12-05 · **audio** `a.study-of-god.sovereignty` → GitHub Releases + archive.org (9.3 MB) · `a.study-of-god.sovereignty.m4a`
- 2026-12-05 · **audio** `a.study-of-god.unconventional-god` → GitHub Releases + archive.org (6.5 MB) · `a.study-of-god.unconventional-god.m4a`
- 2026-12-05 · **audio** `a.study-of-god.transcendence` → GitHub Releases + archive.org (3.8 MB) · `a.study-of-god.transcendence.m4a`

---

## [1.0.2] — 2026-12-05

### Added — Offline audio system (download-then-play, no APK size change)
- **Native downloader** (`AudioStore.java`): topic audio downloads to app
  storage over HTTPS with host allowlist (GitHub Releases + archive.org,
  re-validated on every redirect hop), 100 MB cap, free-space checks,
  temp-file + rename-on-complete — a partial file can never be served
- **In-app serving** via `shouldInterceptRequest`:
  `https://org.shishyataroadmap.app/_local/audio/<name>` (canonical-path
  checked, Range supported) — playback works fully offline once downloaded
- **Narrow JS bridge** `AudioDL` (`start`/`info`/`remove` only, annotated
  `@JavascriptInterface`), progress/results pushed back JSON-escaped through
  `window.__audioEvent`
- **📥 download UI**: 4th badge on audio rows (📥 → live % → green ✓),
  matching button in the mini-player; tap again to delete
- **Dual-host failover end-to-end**: playback and download both try
  GitHub → archive.org mirror → error+retry; freshness = stored source URL
  still matches the manifest (`?v=` stamp forces re-download)
- **Local-first playback**: downloaded+fresh audio plays from disk, with the
  remote chain kept as fallback (LOCAL → GitHub → archive.org)
- Mini-player error handling hardened: mirror swap, generation counter kills
  stale-play failures, fatal state resets ⏸ → ▶

### Added — Content pipeline tooling (local only, never shipped)
- `upload_audio.py`: ffmpeg → mono 48 kbps m4a → GitHub Releases
  (`shishyata-audio` repo) + archive.org (item `shishyata-audio`) →
  manifest `audio`/`audioMirror` fields → auto changelog line → `--push`
- Curriculum parser reproduces the app's topic keys exactly (173/173
  verified against runtime keys, incl. `books(OT/NT)` expansion)
- Python venv at `.venv/` (3.10), gh CLI authenticated, `.env` holds
  archive.org S3 keys (gitignored — never committed, never in chat)
- First 4 lectures published to both hosts (see Content releases above)

### Changed
- `build_apk.ps1` compiles all Java sources (was MainActivity only)
- `.gitignore` added (keystore, `.env`, venv, audio, build artifacts)

---

## [1.0.1] — 2026-12-05

### Fixed — Curriculum (8 sub-topics were invisible)
- **`प्रारम्भिक विधर्म — Early Heresies` / `आधुनिक विधर्म एवं उत्तर —
  Modern Heresies`** passed their children array into the wrong argument, so
  the 8 sub-topics (Gnosticism, Arianism, Pelagianism, Sabellianism,
  Relativism, Universalism, Word of Faith, duplicate Prosperity Gospel) never
  rendered and garbage English text showed instead. Both now render correctly
- One-time migration in `load()` repairs already-saved localStorage in place —
  **no progress wipe**
- Topic total corrected: 151 → 156 visible leaves (भाग A 44 · B 83 · C 29 —
  see note below)

### Changed — भाग A "परमेश्वर विषय अध्ययन" list
- Removed "Knowing about God vs Knowing God"; the three attributes
  (Transcendence · Unconventional God · Sovereignty) are now top-level items,
  in the order: Transcendence → Unconventional God → Sovereignty → Theophany →
  Trinity → Yahweh Jesus → Holy Spirit (total 15, was 16)
- भाग A subtitle → "Topical · बाइबल के रचयिता परमेश्वर केन्द्रित अध्ययन"

### Changed — Progress storage architecture
- Curriculum **structure now always comes from the APK**; localStorage only
  carries progress/activity forward (matched by title-path, then title).
  Earlier builds trusted the stored structure, so curriculum edits in code
  never reached phones that already had data. Future curriculum fixes now
  ship to existing installs without a progress reset

---

## [1.0.0] — 2026-11-24 (Play-Store-ready)

First complete release build. Signed with release keystore
(see `SIGNATURE.md` — local only, never published to GitHub).

### Added — App
- 4 bottom tabs: **उद्देश्य** (default) · **विश्वास** · **रोडमेप** · **प्रगति**
- उद्देश्य screen with exact aim text + scripture references (no scroll)
- विश्वास: view-only statement of faith (12 declarations, 3 sections)
- रोडमेप: 3-level curriculum (भाग → गोला → उप-विषय → nested) with
  ⬜→🟡→✅ tap progression, x/y parent badges, breadcrumbs
- प्रगति: progress report across the curriculum
- Settings: Light/Dark · 3-level font size · रीसेट
- Light theme default, dark toggle
- **नीति 8:10 verse banner** on the उद्देश्य screen — bold, larger, centered
  red text below the view-only line (works in light + dark theme)

### Added — Remote content pipeline (no rebuild ever needed)
- `manifest.json` auto-fetch from GitHub raw on launch + 🔄 refresh button
- Offline cache fallback → bundled copy fallback (3-layer)
- Stable slug keys per topic for permanent content linking
- 📝🎧🎬 badges on every leaf (grey = "coming soon")
- In-app text modal, in-app audio mini-player, in-app video overlay
  (direct MP4 or YouTube embed — never leaves the app)
- **🎬 परिचय** pill (centered, white) on roadmap screen → plays
  `roadmap.overview` intro video in-app
- Content propagates to users within ~5 minutes of a GitHub commit

### Fixed — YouTube player (2026-11-24, on-device report)
- **Error 153 "Video player configuration error":** since Sep 2025 YouTube
  requires an `HTTP Referer` on embed requests; `file://` pages send none.
  The bundled HTML now loads with an https base URL (`loadDataWithBaseURL`)
  so the iframe request carries `Referer: https://org.shishyataroadmap.app/`
  (Google's documented method + Referer format for side-loaded apps)
- Swallow non-http(s) schemes (`intent://`, `market://`, …) in the WebView —
  the player's "Watch video on YouTube" button can no longer show the
  "Web page not available / ERR_UNKNOWN_URL_SCHEME" error page
- Enable third-party cookies for the YouTube player session
- One-time note: the WebView storage origin changed (`file://` →
  `https://org.shishyataroadmap.app/`), so progress/edits made before this
  build reset once — content itself is unaffected (fetched from GitHub)

### Fixed — UI (2026-12-04)
- **A± font-size button had no visible effect:** all UI text uses `rem` units
  but only `body` font-size was being changed — the root font-size was never
  set. `applyFont()` now sets it (16/18/20px), so छोटा/मध्यम/बड़ा genuinely
  scales every screen; verified no overflow at the largest size

### Fixed — Security audit (2026-11-24, SAST + DAST + Android layer)
- **HIGH:** added missing `android.permission.INTERNET` — without it the
  manifest fetch and YouTube player silently failed on real devices
- **MEDIUM:** replaced debug keystore signing with release keystore
  (`CN=Christ Alone Ministries`, valid to 2054) — required for Play Store
- MainActivity: `setMediaPlaybackRequiresUserGesture(false)` so in-app
  video autoplays on tap

### Security posture (verified)
- 0 hardcoded secrets · 0 dangerous functions · all manifest data escaped
  (compromised GitHub content cannot execute code)
- HTTPS only, no cleartext, single exported activity, minimal permissions
- Remaining accepted LOWs: `allowBackup=true` (progress restore feature),
  dev-only preview-server headers → **enable 2FA on GitHub account**

### Changed
- भाग A restructured: 4 circles (परमेश्वर विषय अध्ययन 0/16 · परमेश्वर का
  वचन 0/6 · परमेश्वर के लोग 0/20 · परमेश्वर का कैलेंडर 0/3) incl.
  "Jesus as King" sub-topic
- Roadmap overview transcript text ships as `roadmap.overview.text`

### Planned (pre-Play-Store)
- Bump `targetSdkVersion` 34 → 35+ to meet Google Play's target-API
  rule for new apps (found by the Android APK audit module)

---

## Pre-release (superseded)

- **2026-11-22** — initial curriculum build, debug-signed
  (`Roadmap.apk` / early `Shishyata_Roadmap.apk`). Uninstall before
  installing any release build (signature mismatch).
