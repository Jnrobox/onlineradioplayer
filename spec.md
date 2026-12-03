# Online Radio Player — Development Spec

> **Purpose of this file:** complete, self-contained development prompt for building the app described below. It is the single source of truth agreed between product owner and developer. Where this spec is silent, mirror the sibling app's conventions.

| | |
|---|---|
| **Project name** | Online radio player |
| **App name (title shown in UI)** | Online Radio Player |
| **Repository** | https://github.com/Jnrobox/onlineradioplayer |
| **Hosting (GitHub Pages)** | https://jnrobox.github.io/onlineradioplayer/ |
| **Design-language reference (sibling app)** | https://jnrobox.github.io/radio-youtube/ |
| **Data backend for import** | YouTube — user's own **unlisted** playlists, name prefix `OnlineRadioPlayer)` |
| **Spec version / date** | v1.2 draft — 2026-12-01 (rev: no stations.json; PLAYLISTS picker; DEFAULT star; **boot with last station**, default is the fallback) |

## 1. Overview

A one-page static web app that plays live internet radio streams, shows the **real now-playing track** (parsed from ICY in-band stream metadata), and gives each user a **personal station list** with **no backend at all**.

- The app ships with a single **hardcoded fallback station** (*1.FM - Costa Del Mar Chillout*). On first run it is the only station in the list and the DEFAULT.
- Users build their own list by **importing from their own YouTube account**: any **unlisted playlist whose title starts with `OnlineRadioPlayer)`** works as an importable "station pack"; its **description text is the data file** (format §7), imported read-only — exactly like the sibling app imports `Radio)`-prefixed playlists.
- The station list, the starred **DEFAULT** station, and settings live in `localStorage` — the local list IS the database. No catalogue file exists.

The app is **independent** from the sibling radio-youtube player. It shares design language and the YouTube-auth pattern, but no code, no data, and no `localStorage` key namespace.

## 2. Hard technical constraints

1. **Pure static hosting** on GitHub Pages. No server, no build step, no bundler, no npm.
2. **File set (v1):**
   - `index.html` — the entire app: UI, logic, and the hardcoded fallback station const (single file, like the sibling player);
   - `README.md`, `spec.md` — docs.
   - **There is NO `stations.json`** (removed by owner decision 2026-11-27): no shared catalogue file, no runtime catalogue fetch. The app's only data sources are the hardcoded fallback, `localStorage`, and YouTube import.
3. **Tailwind CDN + Google Fonts (Inter)** allowed (sibling does the same).
4. **No Google Drive**, no Drive API, no server-side proxy, no database.
5. **YouTube access is read-only** (`https://www.googleapis.com/auth/youtube.readonly`). The app never writes to YouTube. Never scrape `youtube.com` HTML pages (CORS-blocked from browsers and fragile) — only the official Data API v3.
6. **localStorage namespace:** every key this app touches MUST start with `orp_`. Never read/write the sibling's `radio_*` key family (same origin `jnrobox.github.io` shares storage between paths!).
7. **Audio:** HTML5 `<audio>` element; `crossOrigin="anonymous"` (needed for the Web Audio analyser; verified working with 1.FM streams which send `Access-Control-Allow-Origin: *`).
8. Modern evergreen browsers; must handle Safari/iOS quirks (see §3.6).

Any new permission (scope, origin) not listed here requires a spec amendment.

## 3. UI specification

One column, smartphone-first, styled after the sibling player's design DNA.

### 3.1 Design tokens (match sibling)

| Token | Value |
|---|---|
| Page background | `#020617` (slate-950), body text `#f8fafc` |
| Card look | `.glass`: `rgba(15,23,42,0.9)` + `backdrop-filter: blur(20px)` + 1px border `rgba(255,255,255,0.08)` |
| Card geometry | single column, width ~`20rem`–`24rem` (`w-80`–`w-96`), border-radius ~`2.5rem`, tall rounded card, shadow-2xl |
| Accent | cyan **`#22d3ee`** (`text-cyan-400`); active-button glow `drop-shadow(0 0 8px rgba(34,211,238,0.6))` |
| Font | Inter (400/600/800) via Google Fonts |
| Micro-labels | tiny uppercase, wide tracking (`text-[10px] tracking-[0.3em] uppercase text-gray-500`) |
| Marquee | horizontal auto-scroll for long titles (sibling CSS keyframes) |
| Scrollbars | 4px slim custom scrollbars (thumb `#1e293b`, radius 10px); hidden on mobile scroll containers |
| Active list row | `color:#22d3ee; background:rgba(34,211,238,0.1); border-left:3px solid #22d3ee` |

### 3.2 Layout, top → bottom (sketch)

```
┌──────────────────────────────┐
│   ▁▄█▆▂  visualizer (§3.4)   │
│   ONLINE RADIO PLAYER  · LIVE│  micro-labels row; LIVE dot while streaming
│  ♪ marquee — station - artist - track→│  station name + ICY StreamTitle
│  elapsed 12:34               │  listening timer (mono); no duration for live
│  [⇄] [|◀] [ ⏵/⏹ ] [▶|] [🗑]  │  shuffle (5 modes, badge) · prev-station · play/stop · next-station · reset
│  🔈 ───────●────────────     │  volume row (shown at MAX, disabled on iOS)
│  STATIONS            PLAYLISTS│  STATIONS = plain label; PLAYLISTS = import menu
│  ┌────────────────────────┐  │
│  │ [img] Station Name  ★  │  │  thumbnail LEFT of name; star = set DEFAULT
│  │        genre           │  │
│  └────────────────────────┘  │
│        …scrollable…          │
│  ＋ ADD STATION (pinned row) │
└──────────────────────────────┘
```

- Prev/next step through the **station list** (§4); shuffle = 5 cycled modes (§3.4a): just-shuffle (one-shot) or auto-rotate every 5/10/30/60 min.
- Play/stop: main white circle (invert style) like sibling.
- **PLAYLISTS** label opens the YouTube playlist picker/import modal (§3.8).

### 3.3 Track info area
- Single marquee line = **`station - artist - track`** when the ICY `StreamTitle` has a `" - "` split (artist / track); **`station - track`** when it has no split; just the **station name** when there is no metadata. The line always leads with the current station's name.
- Small pulsing **LIVE dot** + `LIVE` micro-label while streaming; `STOPPED` when idle.

### 3.4 Visualizer
- 5 vertical bars, height animated, gradient cyan→blue→indigo→purple→pink (sibling `.bar` CSS).
- **Real mode:** `AnalyserNode` fed by `MediaElementAudioSourceNode` from the `<audio>` element (`crossOrigin="anonymous"`; works on CORS-open streams like all 1.FM).
- **Fallback mode:** analyser taints (CORS) or stays flat ~3 s → decorative pulse animation (random gentle heights). Auto-detect, zero-friction switch.

### 3.4a Shuffle (5 cycled modes)
- One shuffle button cycles **5 modes** in a loop: **just-shuffle → 5 → 10 → 30 → 60 → just-shuffle**. Each click advances the mode AND immediately shuffles to a random station (feedback).
- **just-shuffle** (icon, no badge): instant one-shot random station, no auto-rotate (legacy behaviour).
- **5 / 10 / 30 / 60** (icon badge shows the number): also **auto-rotate** to a random station every N minutes **while playing**. Countdown resets on any station change / resume; paused or stopped → timer off.
- Mode persists in `orp_shuffle_mode` (0/5/10/30/60) and is restored + badged on boot.
- The badge is a small cyan pill overlaid at the top-right of the shuffle icon; `hidden` in just-shuffle mode.

### 3.5 Status system & undo
- Transient status line/toasts (green success / red error / blue info), auto-hide ~5 s.
- Station **remove → 5 s UNDO toast**; no confirm dialogs anywhere except "Reset to default".

### 3.6 Platform quirks
- **iOS:** programmatic volume ignored → lock the slider at MAX, disabled + dimmed (real volume = hardware buttons; sibling hides the row, this app shows an honest locked indicator).
- **Autoplay policy:** starting the boot station (last played, or the default fallback) on page load may be blocked (`NotAllowedError`) → show "Press Play to resume …" info, NOT an error.

### 3.7 STATIONS list — row anatomy & interactions

Every station renders as a row:

```
[ thumbnail ]  Station Name        ★   ← star: set as DEFAULT station
               genre
```

- **Tap row** → play that station (becomes the active row, cyan highlight).
- **★** — sets this station as the **DEFAULT** (see §4.4): saves `orp_default_id`, toast "Default station: <name>". Exactly **one** star is filled at any time (the current default); tapping a star on another row simply moves it. There is no "un-star".
- **Remove ✕** (visible on row or in the edit sheet) — removes the station with a 5 s UNDO toast (§3.5). Removing an imported station registers its id in `orp_hidden` so re-imports don't resurrect it (§4.5).
- **Reorder** — via ↑/↓ arrows in the edit sheet; list order = navigation order for prev/next, persisted.
- **＋ ADD STATION** — pinned as the last row of the list; opens the station form below for a new entry.

**Station form (glass sheet, opens from ✎ edit or ＋ ADD):**
fields `id` (auto-suggested kebab-case from name, editable), `name`, `stream URL`, `genre`, `image URL`, `tags` + **TEST STREAM** button (§8.2) + Save / Cancel. Save validates id uniqueness, name and http(s) stream URL.

### 3.8 PLAYLISTS modal (YouTube import)

Opens on the **PLAYLISTS** label (§3.2). Glass modal, sibling's PLAYLISTS-modal pattern:

1. **Loading state** while OAuth + fetch run ("Waiting for Google sign-in…", "Fetching your playlists…").
2. **Picker list**: one row per playlist in the user's account whose title starts with `OnlineRadioPlayer)` — shows the playlist title. **Tapping a row imports that playlist immediately** (parse §7 → merge §6.5); a result line shows the summary: `Imported: N stations (u updated, s skipped, h hidden)`; the modal stays open on the result (user may import several packs one by one).
3. **Empty / error states** (§6.4).
4. Bottom of modal: **PASTE DESCRIPTION** fallback (§6.6) and a short instruction hint:
   `Create an unlisted YouTube playlist named "OnlineRadioPlayer) my list" and paste your stations into its description (format §7).`
5. **DONE** closes the modal.


## 4. Data model — localStorage list + hardcoded fallback

> *Revision note (2026-11-27): the previous draft had a `stations.json` catalogue + patch overlay. Per owner decision this is simplified: **no catalogue file**. The localStorage list IS the database; the only hardcoded data is the fallback station.*

### 4.1 Hardcoded fallback (inside `index.html`)

```js
const FALLBACK_STATION = {
    id: "1fm-costa-del-mar",
    name: "1.FM - Costa Del Mar Chillout",
    stream_url: "https://strm112.1.fm/costadelmarchillout_mobile_mp3",
    genre: "chillout",
    image_url: "https://ie.radio.net/300/costadelmar.png?version=7ca58433d02bcd777d68793546345464",
    tags: []
};
```

- This is the ONLY station the app knows out of the box. On **first run** it is the single list entry and the DEFAULT that the app starts with.
- Its `id` intentionally matches the owner's YouTube test row (`1fm-costa-del-mar`, Appendix A) — importing that playlist skips that row (fallback guard, §6.5) instead of duplicating; the fallback's fields stay under the user's local/form control.

### 4.2 localStorage keys (all `orp_`-prefixed)

| Key | Type | Meaning |
|---|---|---|
| `orp_stations` | array of station objects | **The station list in display/navigation order.** Entry: `{id, name, stream_url, genre, image_url, tags[], auto?}`. `auto:true` is set on entries created by YouTube import. |
| `orp_default_id` | string (id) or absent | The user-starred **DEFAULT station** (§4.4). Boot fallback when there is no last station. |
| `orp_last_station` | string (id) or absent | The **last selected station** (§4.3) — written on every `selectStation()`; on boot it boots in place of the default (if present in the list). |
| `orp_hidden` | array of ids | Ids the user deleted after import — never resurrected by re-import (§4.5). |
| `orp_volume` | number 0–1 | Persisted volume. |
| `orp_sync_time` | epoch ms | Last successful playlists fetch — persisted, restored on boot, shown in PLAYLISTS modal. |

### 4.3 First run & boot sequence

```
boot():
  1. list = JSON.parse(localStorage.orp_stations)
     if list is missing, empty or corrupt → list = [ FALLBACK_STATION ]; save orp_stations
  2. lastId    = localStorage.orp_last_station
     defaultId = localStorage.orp_default_id
     station = list.find(id === lastId)                       // ① last played wins
               || list.find(id === defaultId) || list[0]      // ② starred default  ③ first
  3. render everything; select that station (records orp_last_station); attempt play() with autoplay-grace (§3.6)
```

- **Last station wins:** `orp_last_station` is written on every `selectStation()`. On boot it takes precedence over the starred DEFAULT; the DEFAULT (or fallback, or first) is used only when there is no last station (or it was deleted).
- The fallback is **logically overwritten** by the star: once `orp_default_id` points at another station, the fallback is used only as an ordinary list entry (it may even be deleted by the user like any other).
- If the user deletes every station, boot reseeds the fallback (the app is never empty).

### 4.4 DEFAULT station (the ★ rule)

- Tapping a row's ★ sets that station as DEFAULT: `orp_default_id = id`, toast "Default station: <name>."
- Exactly **one** filled star at a time; moving the star is the only action (no un-starring).
- **Boot precedence:** the **last station** (`orp_last_station`, §4.3) boots first; the DEFAULT (or fallback) is used only when there is no last station. (v1.2 reintroduced "last station" restore, superseding the v1.1 default-only boot.) The ★ DEFAULT still sets the boot *fallback* and the "Reset to default" target.

### 4.5 List mutations

- **Add** (＋ ADD STATION row, §3.7): append to `orp_stations` (ids must be unique; kebab-case suggested).
- **Edit** (✎): change fields in place; id can change only if it stays unique (warning: changing an imported id breaks the id-matching refresh/de-dupe for that entry).
- **Remove** (✕): delete from `orp_stations` + 5 s UNDO. If the entry was imported (`auto:true`) → also append its id to `orp_hidden` (prevent resurrection on re-import). Always keep at least one station — refuse removing the last one (button disabled).
- **Reorder** (↑/↓ in edit sheet): reorders `orp_stations` (the array order is the prev/next order).
- **Reset to default** (confirm): `orp_stations = [FALLBACK_STATION]`, clear `orp_default_id`, `orp_hidden`, sync status.

## 5. Playback engine

1. One hidden `<audio id="audio-player" crossOrigin="anonymous" preload="none">`.
2. Station click / prev / next / shuffle → stop current, set `src`, `load()`, `play()`. Shuffle auto-rotate (§3.4a) is re-armed on (re)play and cleared on pause/stop.
3. `play()` promise rejected:
   - `NotAllowedError` during page-load boot (last/default station) → info status "Press Play to resume …" (§3.6);
   - other errors → error status "Failed to play … The link may be broken."
4. Persist `orp_volume` on every change (restore immediately on boot). `orp_last_station` is persisted on every `selectStation()` and restored on boot (§4.3); the DEFAULT (§4.4) is the boot fallback.
5. **Media Session API** updated with station name, track title, artwork → OS/lock-screen controls.
6. NO seek bar for live streams: the "elapsed" panel shows a mono listen-time counter (mm:ss since playback start) and an indeterminate pulse bar instead of position.

## 6. YouTube import (PLAYLISTS)

### 6.1 Where the data lives
In the user's **own YouTube account**: one or more **unlisted playlists** whose **title starts with `OnlineRadioPlayer)`**. Each playlist's **description holds a station text file** (format §7) and acts as an importable "station pack" (e.g. `OnlineRadioPlayer) chill pack`, `OnlineRadioPlayer) news`). Unlisted is the required privacy level — visible to the owner, invisible to search/others.

### 6.2 Auth
- Google Identity Services token flow — **same pattern as sibling** (load `https://accounts.google.com/gsi/client`; `google.accounts.oauth2.initTokenClient`).
- Scope: `https://www.googleapis.com/auth/youtube.readonly` only.
- Client ID: reuse sibling's `177628110222-km3t6tl1kei85qtsg2u01flm4il4kbpq.apps.googleusercontent.com` (origin `jnrobox.github.io` already authorized) or a dedicated one — single const at the top of index.html.
- Token short-lived (~1 h); request fresh per import session; persist nothing except `orp_sync_time`.

### 6.3 Import flow (PLAYLISTS modal §3.8)
```
click PLAYLISTS
  → requestAccessToken (popup; silent repeat while Google session live)
  → GET https://www.googleapis.com/youtube/v3/playlists
        ?part=snippet&mine=true&maxResults=50        (paginate via nextPageToken)
        with  Authorization: Bearer <token>
  → filter playlists: snippet.title startsWith 'OnlineRadioPlayer)'
  → render ALL matches in the picker (title per row)            // multi-playlist: core
  → user taps a playlist row → its snippet.description is already
        in the same response (part=snippet) — no extra API call needed
  → parse description with the §7 parser (v:1)
  → merge rows into orp_stations (rules §6.5)
  → status: 'Imported: N stations (u updated, s skipped, h hidden)' + save orp_sync_time
  → modal stays open; user may import more packs; DONE closes
```

### 6.4 Empty & error states
- No prefix match → instruction (also as modal hint): `Create an unlisted YouTube playlist named "OnlineRadioPlayer) my list" and paste your stations into its description (format §7).`
- Sign-in failed / API error → red status with the error text; nothing else changes.
- GSI client not loaded yet ("Google sign-in is still loading, try again…") — same guard as sibling.

### 6.5 Merge semantics (import into `orp_stations`)
For each parsed row with id `rid`:
- `rid == FALLBACK_STATION.id` (`1fm-costa-del-mar`, §4.1) → **skip**, count `s` — the built-in fallback can never be replaced by an import (editing it stays a deliberate form action);
- `rid ∈ orp_hidden` → **skip**, count `h` (deleted stations never resurrect);
- `rid` exists in list → if entry has `auto:true` → overwrite its fields from the row (YouTube wins, count `u`); if manual (no `auto`) → keep local, skip, count `s`;
- otherwise → append `{...row, auto:true}` to `orp_stations`, count toward `N`.
Summary line always shows: `(u updated, s skipped, h hidden)`.

### 6.6 Fallback import: PASTE DESCRIPTION
Textarea at the bottom of the PLAYLISTS modal: paste any playlist description text → identical §7 parser → identical §6.5 merge. Zero network, zero OAuth — the offline path and dev-test harness.

## 7. Station text format (v:1) — NORMATIVE

Owner-defined, verified against a live test playlist (`PLQB0RUCGi_0k`, title `OnlineRadioPlayer) Default playlist`). The description contains:

```
v:1
# id | name | stream_url | genre | image_url | tags
1fm-costa-del-mar | 1.FM - Costa Del Mar Chillout | https://strm112.1.fm/costadelmarchillout_mobile_mp3 | chillout | https://ie.radio.net/300/costadelmar.png?version=7ca58433d02bcd777d68793546345464 | none
```

**Structure:** API version in the 1st line (`v:1`), then a commented header defining the data fields: `# id | name | stream_url | genre | image_url | tags`, then one station per line.

### 7.1 Parsing rules (strict + documented leniencies)
1. Line endings: accept `\n` and `\r\n`. Split lines.
2. **Line 1 MUST be `v:1`** (trimmed). If absent or a different version → abort with status `Unsupported format version` (forward compatibility guard).
3. Lines starting with `#` → comments, ignored (reserved for any future metadata). Blank lines ignored.
4. Data rows: split on `|` → trim every field. **Values must never contain `|`.**
5. Columns (by position, order fixed): `id`, `name`, `stream_url`, `genre`, `image_url`, `tags`.
   - Required minimum: `id`, `name`, `stream_url` (3 columns).
   - `genre` optional (missing → `""`).
   - `image_url` optional; missing/empty → default cover `res/speaker1.png` (also the render-time `onerror` fallback when an image can't load).
   - `tags` optional, comma-separated; `"none"` and `""` normalize to `[]`.
6. Validation: `stream_url` must start with `http://` or `https://`; `id` non-empty and matching `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` (letters/digits/`-`/`_`/`.`, max 64) — an invalid id rejects the whole parse with a status error (injection-safe ids only).
7. **Auto-fix heuristics (count and report):**
   - if field #3 (`stream_url`) is not a URL but field #4 is → the row has `genre` and `stream_url` swapped → swap them, count as `auto-fixed` (this exact mistake occurred in the real test data);
   - duplicate `id` → last occurrence wins, count as `duplicate skipped`.
8. Invalid rows (missing required fields, non-URL stream) → skip, count, do not throw.
9. Status summary after parse: `Synced: N stations (a auto-fixed, d duplicates, s skipped) from "<playlist title>"`.
10. Description capacity ~5000 chars ≈ 40+ stations per playlist. Not enforced by the app; document in modal hint.

### 7.2 Export direction
**There is no export.** The format is one-way (YouTube → app). Users author/edit their list in YouTube (Playlist → Details → description), then hit SYNC. In-app edits stay local to the device. (Export links/QR are backlog §9.)

## 8. Now-playing — ICY in-band metadata engine

Station stream titles are read live from the audio streams themselves:

1. Poll only while playing; per station, every **30 s**; per-request timeout **8 s**.
2. `fetch(stream_url, { headers: { 'Icy-MetaData': '1' } })` → read response header `icy-metaint` (e.g. `16000` for 1.FM). No metaint → station has no metadata → single strike.
3. Consume the byte stream: `[metaint bytes audio][len][len*16 bytes metadata]` — read the first metadata block, `reader.cancel()`, decode `StreamTitle='…'` (regex `StreamTitle='(.*?)';`).
4. Title → split rule §3.3; update marquee + Media Session.
5. **Strike system:** 2 consecutive failures/no-metadata for a station → show "Now playing info not available", stop polling that station (reset the strike counter when switching stations).
6. Works only where streams (a) embed ICY metadata and (b) send CORS headers — e.g. **all `strm112.1.fm` 1.FM streams do** (`Access-Control-Allow-Origin: *`, `Icy-MetaData` in allowed headers). Other stations degrade gracefully.

### 8.1 Known-good probes (for dev verification)
- `https://strm112.1.fm/costadelmarchillout_mobile_mp3` → `Content-Type: audio/mpeg`, `icy-metaint: 16000`, live `StreamTitle` (observed: "Rodg - Perfect Night", later "Triangle Sun - Back to Infinity" — values change constantly).
- `https://strm112.1.fm/chilloutlounge_mobile_mp3` and `deephouse_mobile_mp3` → same mechanism verified.
- pcradio/laut.fm/mediaonline streams → typically **no CORS** → strike/fallback path.

### 8.2 TEST STREAM button (station form §3.7)
Runs §8 once against the entered URL and reports: `✓ works + shows track info` / `✓ works, no track info` (stream OK, no ICY/CORS) / `✗ dead link`. Reuse the same fetch code with smaller timeout (5 s), stand-alone (not part of the 30 s poll loop).


## 9. Backlog (explicitly NOT in v1)

- Export/Import: backup links (`#s=<base64>`), QR transfer between devices, file download/upload.
- Tag-based filter for the station list (tags parsed already).
- Per-station source attribution badge (which playlist/date it was imported from).
- PWA manifest + offline shell.
- Localization (UA/RU) — v1 UI is English; station data stays as-authored.
- Real-visualizer polish (FFT band mapping to the 5 bars).

## 10. Conventions & code standards

1. Single `index.html` app; app config at top following the owner's tradition:
   ```js
   const AppTitleStr = "Online Radio Player";
   const AppVersionStr = "<YYYYMMDD>";      // date-stamped, see sibling/owner history
   console.log(AppTitleStr + " ver. " + AppVersionStr);
   document.title = AppTitleStr;
   ```
2. Comments in English; console prefixes `[Stations]`, `[NowPlaying]`, `[Sync]`, `[Init]`.
3. No frameworks; Tailwind CDN + vanilla JS; localStorage only behind `orp_` prefix.
4. Only external scripts: Google Fonts, Tailwind CDN, GSI client (dynamic). The YouTube IFrame API is NOT used (this app embeds no YouTube players).
5. All DOM ids kebab/camelCase consistent with owner's previous apps (`audio-player`, `station-image`).
6. Treat §2 as hard walls: any new permission (scope, origin, external host) requires a spec amendment.

## 11. Acceptance checklist

- [ ] `index.html` loads at https://jnrobox.github.io/onlineradioplayer/ ; inline JS passes `node --check`; **no `stations.json` fetch anywhere** (the file does not exist).
- [ ] **First run** (fresh browser profile / cleared storage): exactly ONE station in the list — "1.FM - Costa Del Mar Chillout" with image + genre; it is selected; autoplay handled gracefully (§3.6).
- [ ] Play/stop, prev/next, shuffle across the list; volume persists (`orp_volume`).
- [ ] **Shuffle modes (§3.4a):** button cycles just-shuffle → 5 → 10 → 30 → 60 → just-shuffle; badge shows 5/10/30/60 (hidden for just-shuffle); in a timed mode a random station is auto-selected every N min while playing (timer off when paused/stopped); `orp_shuffle_mode` persists across reloads.
- [ ] **Last-station boot:** play a station (or use next/prev), then reload → **that last station boots** (not the fallback); `orp_last_station` saved and the row is highlighted.
- [ ] **DEFAULT star (fallback):** with no last station set, star another station → reload → that station boots; exactly one filled star; `orp_default_id` saved. (DEFAULT is the boot fallback; the last station takes precedence when present.)
- [ ] **Remove:** ✕ removes with 5 s UNDO; removing an imported station records `orp_hidden`; re-import of the same playlist does NOT resurrect it; removing the last remaining station is refused.
- [ ] **PLAYLISTS:** read-only consent only; picker lists ALL `OnlineRadioPlayer)`-prefixed playlists; importing the test playlist `PLQB0RUCGi_0k` results in exactly ONE `1fm-costa-del-mar` entry in the list (same id as fallback → skipped by the fallback guard §6.5, no duplicates).
- [ ] Import summary shows counts: `Imported: N stations (u updated, s skipped, h hidden)`.
- [ ] **Paste-import** of the same description text works with NO network; identical merge results.
- [ ] **Now-playing:** the line shows `station - artist - track` for the fallback (1.FM) station within ~1 s of playback (station name leads); a non-ICY/CORS station shows just the station name and polling stops after 2 strikes.
- [ ] Visualizer real data for CORS-open streams; decorative for tainted ones.
- [ ] Edit sheet: saves field changes; reorder persists across reloads; id uniqueness enforced; TEST STREAM shows all three verdict states.
- [ ] `localStorage` audit: zero `radio_*` writes; only `orp_`-prefixed keys; sibling app at /radio-youtube unaffected after a full session.
- [ ] Stream errors surface as status messages, never as silent freezes.

## Appendix A — Verified reference data (2026-11-27 session)

**Test playlist (owner-created):**
- URL: https://youtube.com/playlist?list=PLQB0RUCGi_0k
- Title: `OnlineRadioPlayer) Default playlist` (unlisted per owner)
- Description (exact, post-fix):
  ```
  v:1
  # id | name | stream_url | genre | image_url | tags
  1fm-costa-del-mar | 1.FM - Costa Del Mar Chillout |  https://strm112.1.fm/costadelmarchillout_mobile_mp3 | chillout | https://ie.radio.net/300/costadelmar.png?version=7ca58433d02bcd777d68793546345464 | none
  ```
  (note the accidental double-space after field 2 — parser trims fields; this is a parsing regression test case)

**Streaming facts (live-verified):**
- Playable direct `<audio>` URL: `https://strm112.1.fm/costadelmarchillout_mobile_mp3` (no query param needed) — `Content-Type: audio/mpeg`, 256 kbps, 44.1 kHz, CORS `*`.
- ICY skeleton: request header `Icy-MetaData: 1` (passes CORS preflight — 1.FM allows it in `Access-Control-Allow-Headers`), response `icy-metaint: 16000`, block layout `[16000B audio][len][len×16B metadata]`, payload `StreamTitle='Artist - Track';StreamUrl='';StreamArtwork='';`.
- The plain `<audio>` playback does NOT send `Icy-MetaData`, so playback stays metadata-free — the now-playing probe intentionally runs as a separate short-lived connection.

## Appendix B — Fallback station data provenance

The `FALLBACK_STATION` const (§4.1) is verified copy: stream URL and image URL were live-checked 2026-11-27; `id` and `genre` casing match the owner's YouTube test row (Appendix A) so that importing the test playlist exercises the refresh merge path (`u updated`) rather than adding a duplicate.

## Appendix C — Reserved ids

- `1fm-costa-del-mar` — assigned to BOTH the hardcoded fallback (§4.1) and the owner's YouTube test row. No other station may claim this id.

*End of spec. Owner sign-off pending; v1.1 freeze upon approval.*
