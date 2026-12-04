# Online Radio Player — Development Spec

> **Purpose of this file:** complete, self-contained description of the app **as currently implemented** (shipping state) — the single source of truth for how the app behaves: UI, data model, engines, hard constraints, security posture, and verified acceptance points.

| | |
|---|---|
| **Project name** | Online radio player |
| **App name (title shown in UI)** | Online Radio Player |
| **Repository** | https://github.com/Jnrobox/onlineradioplayer |
| **Hosting (GitHub Pages)** | https://jnrobox.github.io/onlineradioplayer/ |
| **Design-language reference (sibling app)** | https://jnrobox.github.io/radio-youtube/ |
| **Data backend for import** | YouTube — user's own **unlisted** playlists, name prefix `OnlineRadioPlayer)` |
| **Spec version / date** | **v1.4 — 2026-12-04** (describes the app as of the Saved-Playlists model build) |

## 1. Overview

A one-page static web app that plays live internet radio streams, shows the **real now-playing track** (parsed from ICY in-band stream metadata), and gives each user a **personal station list** with **no backend at all**.

- The app ships with a single **hardcoded fallback station** (*1.FM - Costa Del Mar Chillout*). **Bootstrap-only**: it seeds the list on the first run, is then the pinned DEFAULT, and afterwards is an ordinary station — removable/editable like any other; the last-remaining-station guard (§4.5) is what keeps the app at ≥ 1 station.
- Users build their own list from their own YouTube account: any **unlisted playlist whose title starts with `OnlineRadioPlayer)`** is synced into the **Saved Playlists window** (persisted store, §3.8); **tapping an entry appends its stations** — the playlist's **description text is the data file** (format §7), read-only.
- The station list, the starred **DEFAULT** station and settings live in `localStorage` — the local list IS the database. No catalogue file exists; nothing is ever written to YouTube.
- The app is independent from the sibling radio-youtube player: shared design language and GSI auth pattern only; no code, data, or key namespace shared.

## 2. Hard technical constraints

1. **Pure static hosting** on GitHub Pages (the `Deploy main to gh-pages` workflow mirrors the repo to the `gh-pages` branch on every push to `main`; Pages publishes it). No server, no build step, no bundler, no npm.
2. **File set:** `index.html` (the entire app — UI, logic and the hardcoded fallback const); `README.md`, `new_spec.md` (this file); `res/favicon.ico`, `res/speaker1.png` (default cover + onerror fallback), `res/speaker2.png` (tab/apple icons); `src/_build_version_<YYYYMMDD_HHMMSS>.txt` (empty build marker, exactly one); `.github/workflows/deploy.yml`. Editor debug config (`.vscode/`) is workspace-local, git-ignored.
3. **Tailwind CDN + Google Fonts (Inter 400/600/800)** allowed (sibling does the same).
4. **No Google Drive**, no Drive API, no server-side proxy, no database.
5. **YouTube access is read-only** (`https://www.googleapis.com/auth/youtube.readonly`); only the official Data API v3; never scrape YouTube HTML (CORS-blocked and fragile).
6. **localStorage namespace:** every key must start with `orp_` — exactly the eight of §4.2. `localStorage.clear()` is **never** called; the sibling's `radio_*` family is never touched (same-origin paths share storage).
7. **Audio:** one hidden `<audio crossOrigin="anonymous" preload="none">`. **CORS is a hard requirement** — the stream server must send `Access-Control-Allow-Origin`; without it playback fails entirely (playback, ICY polling and Test Stream are all cross-origin requests).
8. **Injection-safe by construction (§9):** station ids are charset-validated at every entry point; user text is entity-escaped; no dynamic inline event handlers.

Any new permission (scope, origin) not listed here requires a spec amendment.

## 3. UI specification

One column, smartphone-first, styled after the sibling player's design DNA.

### 3.1 Design tokens

| Token | Value |
|---|---|
| Page background | `#020617` (slate-950), body text `#f8fafc`; body `overflow: hidden`, flex-centered, `min-h-dvh` + `p-4` |
| Card look | `.glass`: `rgba(15,23,42,0.9)` + `backdrop-filter: blur(20px)` + 1px border `rgba(255,255,255,0.08)` |
| Card geometry | `w-80` / `md:w-96`, radius `2.5rem`, `aspect-[1/2]`, shadow-2xl; max-height `calc(100dvh - 2rem)` (mobile) and `min(730px, calc(100dvh - 2rem))` (desktop) — dynamic-viewport units keep the pinned Add row unclipped by mobile browser chrome |
| Accent | cyan `#22d3ee` (`text-cyan-400`); active-button glow `drop-shadow(0 0 8px rgba(34,211,238,0.6))` |
| Font | Inter (400/600/800) via Google Fonts |
| Micro-labels | 10px uppercase, wide tracking (`tracking-[0.3em]`), `text-gray-500` |
| Marquee | 15 s linear translate animation, applied only when the track title overflows its container |
| Scrollbars | 4 px slim custom scrollbars (thumb `#1e293b`, radius 10 px) |
| Active list row | `color:#22d3ee; background:rgba(34,211,238,0.1); border-left:3px solid #22d3ee` |

### 3.2 Layout, top → bottom

```
┌────────────────────────────────┐
│ ▁▄█▆▂  visualizer (§3.4)       │  5 bars, 10–40 px, 40 px container
│ ONLINE RADIO PLAYER   ● LIVE  │  micro-labels row (versioned app title for 10 s, then plain); LIVE dot while streaming
│ ♪ marquee — station - artist… │  track line; scrolls only when too long
│ elapsed 12:34                 │  mono listening timer; no duration for live
│ [⇄] [|◀] [ ⏵/⏹ ] [▶|] [🗑]   │  shuffle (5 modes + badge) · prev · play/stop · next · reset-to-default
│ 🔈 ───────●──────────────      │  volume row (interactive; on iOS shown at MAX, disabled + dimmed, §3.6)
│ STATIONS              PLAYLISTS│  STATIONS label · PLAYLISTS opens the Saved Playlists window (§3.8)
│ ┌────────────────────────────┐│
│ │ [img] Station Name  ★ ✎ ✕ ││  thumbnail; name; genre; star=default, pencil=edit, trash=remove
│ └────────────────────────────┘│
│        …scrollable…           │
│ ＋ ADD STATION (pinned row)    │
└────────────────────────────────┘
```

- Prev/next step through the **station list** (§4) with wrap-around; shuffle = 5 cycled modes (§3.4a).
- Play/stop: main white circle (invert style) like sibling; the icon + LIVE/STOPPED state are driven by the audio element's own `playing`/`pause` events (`isPlaying` is the single source of truth).
- **PLAYLISTS** opens the **Saved Playlists** window (§3.8) — opening it never starts a sign-in; **＋ ADD STATION** opens the station form (§3.7).

### 3.3 Track info area
- Single marquee line = **`station - artist - track`** when the ICY `StreamTitle` has a `" - "` split (first segment = artist, remainder = track); **`station - track`** without a split; just the **station name** when there is no metadata. The line always leads with the current station's name; Media Session title/artist update live from the same parse.
- Pulsing cyan **LIVE dot** + `LIVE` micro-label + mono **elapsed counter** while streaming; `STOPPED` and hidden counter when idle. No seek bar or duration for live streams. Elapsed format: `M:SS` below one hour, `H:MM:SS` at/over one hour.

### 3.4 Visualizer
- 5 vertical bars (cyan→blue→indigo→purple→pink), 4 px wide, rounded; heights 10–40 px with a 0.15 s CSS height transition, bottom-aligned in a 40-px (`h-10`) container.
- **Driver:** one `setInterval` tick (~66 ms) — deliberately **not** `requestAnimationFrame` (iOS throttles rAF; the timer keeps the bars moving through every fallback state).
- **Real mode:** `AnalyserNode` (fftSize 256, smoothing 0.8) fed by a `MediaElementAudioSourceNode` from the `<audio>` element; the AudioContext is attached lazily on first gesture and **re-unlocked on every pointerdown/touchstart/mousedown** (iOS suspends it outside gestures). Analysis: log-spaced band edges `[40, 150, 450, 1200, 4000, 11000]` Hz, per-band gain `[0.9, 1.0, 1.3, 1.7, 2.3]`, gamma 1.6, headroom 0.85; each tick blends 50/50 with the previous level.
- **Fallback mode:** whenever the analyser is absent, tainted (CORS) or suspended (iOS) — i.e. no band exceeds 0.02 — an animated sine wave (`0.32 + 0.5·|sin(t + i·0.9)|`) drives the bars, so they always move while playing. Auto-detect per tick, zero-friction switching.
- Stop: interval cleared, bars settle to 10 px, AudioContext suspended.

### 3.4a Shuffle (5 cycled modes)
- One shuffle button cycles **just-shuffle → 5 → 10 → 30 → 60 → just-shuffle**. Each click advances the mode AND immediately shuffles to a random station (excluding the current where possible; max-5 re-pick guard).
- **just-shuffle** (icon, no badge): instant one-shot random station, no auto-rotate (legacy behaviour).
- **5 / 10 / 30 / 60** (cyan badge shows the number): additionally **auto-rotate** to a random station every N minutes **while playing**. The timer is re-armed on every play/selection and cleared on pause/stop.
- Mode persists in `orp_shuffle_mode` (0/5/10/30/60) and is restored + badged on boot.
- The badge is a small cyan pill overlaid at the top-right of the shuffle icon; hidden in just-shuffle mode.

### 3.5 Status system & undo
- Bottom-center glass **toasts**: success (green) / error (red) / info (cyan), auto-hide 5 s (2.2 s for shuffle feedback), message truncates on overflow. Confirm dialogs: none anywhere except the native `window.confirm` in "Reset to default".
- **Station remove → 5 s UNDO toast.** Undo re-appends the removed station; **if it was the pinned DEFAULT, the UNDO also restores the default pin**.
- **Reset to default → batched UNDO toast**: restores every removed station (dedup on re-add), clears them from `orp_hidden`, and restores the cleared saved-playlists store + last-sync timestamp. The default pin set by the reset is not rolled back (the kept station remains default) — restoring the previous default is a deliberate star-tap away.

### 3.6 Platform quirks
- **iOS:** WebKit ignores `element.volume` (real level = device hardware buttons; unreadable by API). The slider stays **visible, forced to MAX, disabled + dimmed** (`aria-hidden`, not-allowed cursor) with an explanatory row tooltip — "app at full, your device controls loudness". Detection is a UA sniff (iPhone/iPad/iPod; plus iPad-as-Mac via `platform === 'MacIntel' && maxTouchPoints > 1`). The lock is re-applied after every stored-volume write so nothing can un-max it.
- **Autoplay policy:** the boot station (last played or default) attempts `play()` on load; `NotAllowedError` → info toast "Press Play to resume…", never an error. The AudioContext is (re)unlocked inside user gestures (§3.4).
- **Mobile browser chrome:** `100dvh`-based card caps (§3.1) keep the pinned Add row visible above dynamic toolbars.

### 3.7 STATIONS list — row anatomy & interactions

```
[ thumbnail ]  Station Name        ★ ✎ ✕
               genre
```

- **Tap/click row** → play that station (row becomes the active cyan-highlighted entry; records `orp_last_station`).
- **★** — set as **DEFAULT** (§4.4): saves `orp_default_id`, toast "Default station: <name>"; exactly one filled star at any time; no un-starring.
- **✎** — opens the edit form (below). **✕** — remove with the 5 s UNDO toast. Hard guard: the **last remaining station cannot be removed** (button disabled). The fallback is an ordinary station once the list holds more than one.
- Rows and the PLAYLISTS label are **keyboard-accessible**: rows are `role="button"` + `tabindex="0"` (Enter/Space plays); star/pencil/trash are real `<button>`s with native activation; all actions are **event-delegated** on the list container, ids read from `row.dataset` (§9).
- **＋ ADD STATION** — pinned last row; opens the form for a new entry.
- **Reset to default** (🗑 transport button): native confirm (mentions both effects); keeps ONLY the effective default station, soft-removes the rest to `orp_hidden`, and **clears the saved playlists + last-sync store** (pristine first-start shape; batched UNDO restores both, §4.5).

**Station form (glass modal, opens from ✎ or ＋):** fields `name`, `id` (kebab-case auto-suggested from the name on add; **immutable on edit**), `stream URL` (labelled "server must allow CORS"), **TEST STREAM** (§8.2), `genre`, `image URL`, `tags`, plus **Order** ↑/↓ (edit mode only, hidden at one-station). Save validation per §4.5. Close: ✕, Cancel, backdrop click, or Escape.

### 3.8 PLAYLISTS modal — the "Saved Playlists" window
- Opens from the **PLAYLISTS** label (also Enter/Space). Glass modal titled **Saved Playlists**. Opening it **never triggers OAuth** — it renders the persisted saved-playlists store (`orp_playlists`) + the status line.
- **Status line** (`#pl-status`): `Last sync: <ts>` (from `orp_sync_time`) on open; in-flight states ("Waiting for Google sign-in…", "Syncing playlists from your account…") during a sync; `Synced: N playlist(s) match "OnlineRadioPlayer)" (of M total)` after a sync; red error text on failures (§6.4).
- **List** (`#pl-picker`): one row per saved playlist — icon + clean title (prefix stripped) + a trash button. Empty state (first start / all entries deleted): "No saved playlists yet". Rows are `role="button"` + Enter/Space = import; the trash is a real `<button>`; all actions are event-delegated on the container, ids read from `row.dataset` (§9).
- **SYNC FROM YOUTUBE** button (the only OAuth trigger): GSI token client → fetch `mine=true` playlists (paginated) → filter `OnlineRadioPlayer)` prefix → merge into `orp_playlists` (update-by-id + add-missing; YouTube wins for synced entries) → save `orp_sync_time` → re-render. GSI-not-loaded retry loop (20 × 500 ms) then "refresh the page" error. Entries deleted locally come back on the next sync.
- **Tap a row = import now**: the description is parsed (§7) and merged (§6.5) with zero network → status `Imported N station(s) from "<title>"` + success toast; the modal closes so the appended stations are visible.
- **Trash on a row = local delete** (`deleteSavedPlaylist`): removed from `orp_playlists` only — never touches YouTube and never removes already-imported stations.
- **PASTE DESCRIPTION** fallback (§6.6) below the sync button.
- **DONE** / ✕ / backdrop / Escape close.

## 4. Data model — localStorage list + hardcoded fallback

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

- Bootstrap-only: on **first run** it is the single list entry and is **pinned as the DEFAULT** (`orp_default_id` is set explicitly at seeding). Afterwards it is an ordinary station — removable and replaceable-by-import like any other; only the last-station guard (§4.5) protects the list from emptying, and its fields can be edited via the form (a deliberate user action).
- Its id intentionally matches the owner's YouTube test row (Appendix A); an import containing it **replaces** that row by id (§6.5) — still exactly one entry, never a duplicate.

### 4.2 localStorage keys (all `orp_`-prefixed; exactly these eight)

| Key | Type | Meaning |
|---|---|---|
| `orp_stations` | array of station objects | The list in display/navigation order. Entry: `{id, name, stream_url, genre, image_url, tags[]}` — there is **no `auto` field** (no manual-vs-imported distinction is stored). |
| `orp_playlists` | array of playlist objects | **Saved Playlists window store** (§3.8): every synced `OnlineRadioPlayer)` playlist as `{id, title, description}`. Cleared by reset (§4.5), restored on UNDO; local deletes return on the next sync. |
| `orp_default_id` | string (id) | The user-starred **DEFAULT** (§4.4). |
| `orp_last_station` | string (id) | **Last selected station** — written on every `selectStation()`; on boot it takes precedence over the DEFAULT. |
| `orp_hidden` | array of **station objects** | 5-s-UNDO store of removed stations (full objects). **Not consulted by imports** — a removed station CAN be resurrected by re-import; a suppression guard is backlog (§11). |
| `orp_volume` | number 0–1 | Persisted **slider position** (audio curve applied at runtime, §5.4); default 0.7. |
| `orp_sync_time` | epoch ms | Timestamp of the last successful **sync from YouTube** — persisted, shown in the window status line on open; cleared with the playlists by reset, restored on UNDO (§6.3). |
| `orp_shuffle_mode` | 0/5/10/30/60 | Shuffle mode (§3.4a); restored + badged on boot. |

### 4.3 First run & boot sequence

```
boot():
  1. if localStorage.orp_stations is MISSING (key absent) → seed list = [ FALLBACK_STATION ] AND pin it
     (orp_default_id = 1fm-costa-del-mar — the fallback is the DEFAULT at the beginning).
     (a corrupt/unparseable value reads as an empty list and boots empty — no reseed)
     `orp_playlists` is never seeded — the Saved Playlists window starts empty (§3.8).
  2. volume: apply stored orp_volume to <audio> (progressive curve) and to the slider;
     on iOS force the slider back to MAX/disabled (the lock can't be overridden)
  3. render the station list; restore orp_shuffle_mode + badge (the Saved Playlists status line
     is composed on window open, §3.8 — nothing sync-related to restore here)
  4. bind global events; inject the GSI client
  5. bootStation = last station (id present in list)
                    || effective default = starred default → fallback-if-in-list → first entry
  6. select that station + attempt autoplay (NotAllowedError → info toast, §3.6)
```

- **Last station wins:** `orp_last_station` takes precedence; the DEFAULT (or fallback, or first) is used when there is no last station or it was deleted.

### 4.4 DEFAULT station (the ★ rule)
- Tapping a row's ★ sets that station as DEFAULT: `orp_default_id = id`, toast "Default station: <name>"; exactly one filled star at any time; no un-starring. The DEFAULT is the boot fallback and the "Reset to default" target. Removing the pinned default clears the pin; the remove-UNDO restores it (§3.5).

### 4.5 List mutations
- **Add** (＋): validate — name required; id required + unique (auto-suggested kebab-case from the name) and must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,64}$`; stream url required http(s). Appends to `orp_stations`. Duplicates rejected with a toast.
- **Edit** (✎): change fields in place; **the id is immutable** ("ID cannot be changed on an existing station"); reorder via ↑/↓ (array order = prev/next order, persisted live while the form is open).
- **Remove** (✕): guard (last remaining station); splice + push the full object to `orp_hidden`; clear the default pin if it was the default; stop playback if it was playing; 5-s UNDO restores station + pin.
- **Reset to default** (🗑 + confirm): the **default station** is kept (starred → fallback-if-in-list → first chain), `orp_default_id` is **SET** to it, every other station (the fallback included) is soft-removed into `orp_hidden` (deduped), **the saved playlists store + last-sync timestamp are cleared** (pristine first-start shape), the kept station autoplays, and a batched UNDO restores the removed stations AND the cleared playlists + sync time (the kept station stays the pinned default).

## 5. Playback engine

1. One hidden `<audio id="audio-player" crossOrigin="anonymous" preload="none">`; `isPlaying` is driven ONLY by the element's `playing`/`pause` events — every UI element (icon, LIVE, elapsed timer, ICY poller, shuffle timer, visualizer) hooks that single state.
2. Station click / prev / next / shuffle → stop current (pause + ICY reset), set `currentStationId`, persist `orp_last_station`, re-render, then set `src` + `load()` + `play()`.
3. `play()` promise rejection: `NotAllowedError` during page-load boot → info toast "Press Play to resume…"; any other error → error toast **"Failed to play — the link may be broken or CORS-blocked."**; mid-play stream errors → "Stream error — the link may be broken or CORS-blocked."
4. **Volume:** slider 0–100 stored as 0–1 **position**; applied through a progressive curve — `f(x) = 1.1538·x²` for x ≤ 0.30 (fine control in the quiet range), `f(x) = 1.2802·x − 0.2802` above. Persisted on every input event; restored on boot; iOS lock per §3.6.
5. **Media Session API:** station name/genre/artwork on selection; title/artist updated live from StreamTitle; play/pause/previoustrack/nexttrack handlers.
6. No seek bar for live streams; the elapsed counter behaves per §3.3.
7. Global **Space** toggles play/stop — suppressed when typing in a field, while any modal is open, or when the key event was already consumed by a focused control (§9). **Escape** closes any open modal.

## 6. Playlists — Saved Playlists window + YouTube sync

### 6.1 Where the data lives — the user's own **unlisted** playlists whose title starts with `OnlineRadioPlayer)`. Each playlist's **description holds the §7 station file** ("station pack"). Unlisted is the required privacy level. The app never writes to YouTube. All matches (with descriptions) are persisted in `orp_playlists`, so tapping an entry later imports with zero network.

### 6.2 Auth
- Google Identity Services **OAuth2 token client**: inject `https://accounts.google.com/gsi/client` (injected at boot; a reload-friendly retry loop waits for it), `google.accounts.oauth2.initTokenClient` + `requestAccessToken`, read `resp.access_token` in the callback. Short-lived token (~1 h); request fresh per session; persist nothing auth-related except `orp_sync_time` (fetch timestamp).
- Scope: `https://www.googleapis.com/auth/youtube.readonly` only.
- Client ID: dedicated const `GOOGLE_CLIENT_ID` at the top of index.html. (Use `google.accounts.oauth2.initTokenClient` — the GSI **Identity** `id.getToken` API does not provide scoped OAuth tokens and is not used anywhere.)
- No client ID configured → status "No Google Client ID configured — paste the description instead." (the paste path still works).

### 6.3 Sync + import flow

```
click PLAYLISTS → Saved Playlists window opens — NO OAuth, NO network:
  renders orp_playlists + the "Last sync:" status line (empty state on first start)
click SYNC FROM YOUTUBE → syncFromYouTube → GSI popup (silent re-consent while the Google session is live)
  → GET youtube/v3/playlists?part=snippet&mine=true&maxResults=50  (paginate via nextPageToken; Authorization: Bearer)
  → 401/403 → "YouTube auth failed (HTTP n) — check scopes / paste the description instead."
  → API error → red status with the message
  → filter: title startsWith 'OnlineRadioPlayer)' → merge matches into orp_playlists
    (update-by-id + add-missing; entries deleted locally come back here)
  → status: 'Synced: N playlist(s) match "OnlineRadioPlayer)" (of M total)'; save Date.now() to orp_sync_time
  → window rows (clean title = prefix stripped); tap a row → parse §7 (zero network) → merge §6.5
  → status 'Imported N station(s) from "<title>"' + success toast; the modal closes
```

### 6.4 Empty & error states — no prefix match → instructional hint (also permanently in the modal); sign-in/API errors → red status text; GSI still loading → the retry loop, then "refresh the page". Nothing else changes on failure.

### 6.5 Merge semantics
For each parsed row `ns`:
- `ns.id` already exists in the local list → **replace** that entry with the row (import wins, including over manual in-app edits and over the fallback-station row — repeated imports stay duplicate-free);
- otherwise → **append**.
Counts (added/replaced) go to the console; the user sees an "Imported N station(s)" toast.
Out of scope / backlog (§11): an `auto` manual-vs-imported distinction, an `orp_hidden` re-import suppression guard, and per-row status counts in the UI.

### 6.6 PASTE DESCRIPTION — textarea in the modal; identical §7 parser + §6.5 merge; zero network, zero OAuth. It is the offline/dev-test path.

## 7. Station text format (v:1) — NORMATIVE (strict, all-or-nothing)

```
v:1
# id | name | stream_url | genre | image_url | tags
1fm-costa-del-mar | 1.FM - Costa Del Mar Chillout | https://strm112.1.fm/costadelmarchillout_mobile_mp3 | chillout | https://ie.radio.net/300/costadelmar.png?version=7ca58433d02bcd777d68793546345464 | none
```

**Parsing rules (strict):**
1. Line endings `\n` or `\r\n` (CR stripped); blank lines ignored.
2. **Line 1 must be exactly `v:1`** (trimmed) — otherwise the import rejects with an error.
3. **Line 2 must be exactly** `# id | name | stream_url | genre | image_url | tags`.
4. Data rows: split on `|`, trim every column; values must never contain `|`.
5. Columns by position: `id`, `name`, `stream_url` required (minimum 3 columns); `genre`, `image_url`, `tags` optional trailing. Empty/`none` image → default cover `res/speaker1.png` (also the render-time onerror fallback); `tags` comma-separated, `none`/empty → `[]`.
6. Validation: `id` must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` (injection-safe charset, 64 max — enforced identically in the Add/Edit form); `name` and `stream_url` required; `stream_url` must start with http(s).
7. **Any invalid row rejects the whole pack** with a status error naming the offending row — nothing is imported. There are no leniencies (no general `#`-comment skipping, no swap auto-fix, no skip-and-count); duplicate ids inside one pack effectively resolve last-wins via the replace merge (§6.5).

## 8. Now-playing — ICY in-band metadata engine

1. Polls **only while playing**, every **5 s** per station; per-request abort timeout **6 s**; redundant restarts for the same URL are skipped; strike/title state resets on every station change and stop.
2. `fetch(stream_url, { headers: { 'Icy-MetaData': '1' }, cache: 'no-store' })` → read `icy-metaint` from the response (the station's first non-zero value is remembered for the poll session). No metaint / CORS-unreadable → strike.
3. Consume a byte window of `metaint*2 + 256` bytes via a stream reader, decode, and extract `StreamTitle='…'` with a regex that **tolerates escaped `\'` sequences** inside the quoted title and un-escapes `\<char>` after capture.
4. Title → §3.3 split rule; the marquee and Media Session update only when the title actually changed.
5. **Strike system:** 2 consecutive failures/no-metadata → "Now playing info not available" (the station name shows), polling stops for that station; strikes reset on station switch.
6. Works only where streams (a) embed ICY metadata and (b) send CORS headers — all `strm112.1.fm` (1.FM) endpoints do (`Access-Control-Allow-Origin: *`, `Icy-MetaData` in allowed headers). Others degrade gracefully.

### 8.1 Known-good probes (dev verification) — `https://strm112.1.fm/costadelmarchillout_mobile_mp3` → `audio/mpeg`, `icy-metaint: 16000`, live StreamTitle; `chilloutlounge_mobile_mp3` / `deephouse_mobile_mp3` same mechanism; pcradio/laut.fm/mediaonline typically no-CORS → strike path.

### 8.2 TEST STREAM (station form) — one-shot with a 5 s abort: reachable → `OK · HTTP n · icy-metaint=m · content-type`; HTTP error → red status with the code; network/timeout → "may be blocked by CORS / unreachable". Acts as preflight for the §2.7 CORS requirement.

## 9. Security, accessibility & platform guards

- **Station ids are charset-validated** at both entry points (form save, pack parser): `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` — ids can never carry markup, quotes or parentheses.
- **No dynamic inline event handlers:** station-row actions are event-delegated on the list container; the id is read from `row.dataset.id`, never string-interpolated (there are no `onclick="'…'"`-style interpolations in row markup — a pack-supplied id of the form `x');alert(1);('` is rejected at parse and could not execute anyway).
- **User-controlled text is entity-escaped** (`escapeHtml`) for every name/genre/title interpolated into markup; element attributes are set via DOM APIs.
- **Keyboard access:** station rows and saved-playlist rows (`role="button"`, `tabindex="0"`, Enter/Space), real `<button>`s for star/pencil/trash and the playlist trash, PLAYLISTS label activation, modal-aware Space toggle, Escape-to-close.
- **Accessibility labels:** aria-label on the volume slider; the iOS lock sets `aria-hidden`/`aria-readonly`; station rows and action buttons carry descriptive labels.
- **localStorage is quarantined:** only `orp_*` keys; `clear()` never called; every access try/catch-wrapped.
- CORS openness is a hard playback requirement (§2.7) — surfaced via the form hint and the play-error toasts.

## 10. Conventions & code standards
1. Single `index.html` app; app config consts at the top, followed by a comment header block:
   ```js
   const AppTitleStr = "Online Radio Player";
   const AppVersionStr = "20261203";   // date-stamped per release
   ```
   On load the browser tab + the line-1 micro-label show `"Online Radio Player ver. <YYYYMMDD>"` for **10 seconds**, then settle to the plain app title.
2. Comments in English; console prefixes `[Init]`, `[Stations]`, `[NowPlaying]`, `[Sync]`.
3. No frameworks; Tailwind CDN + vanilla JS (ES6). Tailwind arbitrary values use `_` for spaces inside functions (e.g. `max-h-[calc(100dvh_-_2rem)]`, `md:max-h-[min(730px,calc(100dvh_-_2rem))]`).
4. External scripts: Google Fonts, Tailwind CDN, GSI client (injected dynamically). The YouTube IFrame API is NOT used.
5. `<meta charset="UTF-8">` is the first element of `<head>`, before any script. DOM ids are kebab/camelCase consistent with the owner's apps (`audio-player`, `station-container`, `volume-slider`, …).
6. Housekeeping: exactly one empty `src/_build_version_<YYYYMMDD_HHMMSS>.txt` marker (timestamp = last code change); task audit log in `.cline/CHANGELOG.md`; `.backups/` keeps only the 20 most recent task backups.

## 11. Backlog (explicitly NOT in the current build)
- Export/Import: backup links (`#s=<base64>`), QR transfer between devices, file download/upload.
- Tag-based filter for the station list (tags are parsed already).
- Per-station source attribution badge (imported-from-which-playlist/date), the `auto` vs manual distinction, and an `orp_hidden` re-import suppression guard — deferred (data-model changes; would require a spec amendment).
- PWA manifest + offline shell; localization (UA/RU).

## 12. Acceptance checklist (current build — verified 2026-12-04, Saved-Playlists model)
- [x] `index.html` loads at https://jnrobox.github.io/onlineradioplayer/; all inline scripts pass `node --check`; no `stations.json` fetch anywhere (the file does not exist).
- [x] **First run:** exactly ONE station (1.FM fallback, pinned as DEFAULT) with image + genre, selected; autoplay handled gracefully (info toast, not an error); the Saved Playlists window is empty ("No saved playlists yet") and never auto-syncs.
- [x] Play/stop, prev/next with wrap-around; volume persists through the progressive curve.
- [x] **Shuffle modes:** cycle just-shuffle → 5 → 10 → 30 → 60 with the badge; timed auto-rotate while playing; `orp_shuffle_mode` persists across reloads.
- [x] **Last-station boot:** reload boots the last played station; `orp_last_station` saved; row highlighted.
- [x] **DEFAULT star:** starred default boots when no last station; exactly one filled star; `orp_default_id` saved.
- [x] **Remove:** 5-s UNDO; **the UNDO restores the default pin** when the removed station was the default; the fallback is removable like any station once the list holds more than one; the last remaining station cannot be removed.
- [x] **Keyboard/a11y:** rows + PLAYLISTS are keyboard-activatable; Space toggle suppressed while typing or with a modal open; Escape closes modals.
- [x] **Parser security:** a pack row carrying an injected id (`x');alert(1);('`) rejects the whole import with an "invalid id" status.
- [x] **Saved Playlists (§3.8/§6):** opening PLAYLISTS triggers no OAuth/network; SYNC FROM YOUTUBE persists all `OnlineRadioPlayer)` matches (with descriptions) into `orp_playlists` + `orp_sync_time`; tapping an entry imports with zero network (merge by id — repeat taps duplicate-free, importing the test playlist leaves exactly ONE `1fm-costa-del-mar` entry); local delete is local-only (returns on the next sync); RESET TO DEFAULT clears the window + sync time; the batched UNDO restores stations AND playlists/sync time; paste import works with no network.
- [x] **Now-playing:** fallback station shows `station - artist - track` within ~5 s; non-ICY/CORS stations degrade to the station name after 2 strikes; escaped-quote ICY titles parse.
- [x] **Visualizer:** bars always animate on iOS (interval driver + sine fallback), analyser mode on CORS-open streams; bar heights fit the 40-px container.
- [x] **iOS volume:** slider at MAX, disabled, aria-hidden + tooltip; lock survives boot; Android/desktop slider interactive at the stored position.
- [x] **No dynamic inline handlers in the source** (grep-clean); only `orp_` keys written; `localStorage.clear()` never called.
- [x] **Automated regression harness** (vm, stubbed DOM/localStorage): first-run seeding + explicit default pin, no-OAuth-on-open, sync→`orp_playlists` merge + sync time, network-free entry import (replace-by-id, no dupes), local delete + re-sync resurrection, fallback removable at >1, last-station guard, reset (default-only, playlists + sync time cleared, confirm text) and its UNDO (stations + playlists + sync time), parse rejection + modal-stays-open, XSS escaping of playlist titles, injection-id paste rejection, delegation wiring, `orp_*` key hygiene — **61/61 assertions pass**.

## Appendix A — Verified reference data (2026-11-27)
**Test playlist:** https://youtube.com/playlist?list=PLQB0RUCGi_0k — `OnlineRadioPlayer) Default playlist` (unlisted); description = the §7 sample (contains an accidental double-space after field 2 — the trim handles it; kept as a parsing regression case).
**Streaming facts:** direct playable `<audio>` URL `https://strm112.1.fm/costadelmarchillout_mobile_mp3` (`audio/mpeg`, 256 kbps, CORS `*`); ICY: request header `Icy-MetaData: 1` (allowed by 1.FM's CORS), response `icy-metaint: 16000`, block layout `[16000B audio][len][len×16B metadata]`, payload `StreamTitle='Artist - Track';StreamUrl='';StreamArtwork='';`. Plain `<audio>` playback sends no `Icy-MetaData` — the poller runs as a separate short-lived connection.

## Appendix B — File set & assets (current)
- `index.html` (~1150 lines) — the entire app; `README.md` (user doc); `new_spec.md` (this file).
- `res/`: `favicon.ico` (tab icon), `speaker1.png` (default cover + onerror fallback), `speaker2.png` (tab + apple-touch icon). The unused media `radio1.png/mp4`, `soundwave1.png/mp4`, `speaker1.mp4` (~1.17 MB total) were removed on 2026-12-03 (never referenced; they only bloated the mirror).
- `src/_build_version_20261203_170845.txt` — empty build marker (one file).
- `.github/workflows/deploy.yml` — "Deploy main to gh-pages" mirror on push to `main`; GitHub Pages publishes the mirror.

## Appendix C — Reserved ids
- `1fm-costa-del-mar` — the boot-seeded fallback id (also the owner's YouTube test row). The Add form rejects a duplicate id; an import carrying it **replaces** the existing row by id (never a duplicate); the station is removable like any other once the list holds more than one (editing its fields via the form is the sanctioned change path).

*End of spec (v1.4) — describes the Saved-Playlists model build, verified 2026-12-04.*
