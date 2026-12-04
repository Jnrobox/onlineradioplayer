# Online Radio Player

**Open the app:** https://jnrobox.github.io/onlineradioplayer/

A **single-file, offline-capable live internet-radio player**. Open `index.html` in any modern browser — no build step, no backend, no bundler.

- **Stack:** Vanilla JS (ES6) + Tailwind (CDN). Everything lives in `index.html`.
- **Now-playing:** ICY in-band metadata (`Icy-MetaData: 1`, `icy-metaint` byte-window, `StreamTitle='…'`) polled every **5 s**; 2-strike → "unavailable" fallback.
- **Visualizer:** 5 bars driven by a Web Audio `AnalyserNode` (`fftSize 256`) sampled by a ~66 ms `setInterval` driver (not `requestAnimationFrame` — iOS throttles rAF), with an animated sine-wave fallback whenever the analyser is unavailable or suspended (iOS).
- **Shuffle / Next / Prev / Volume** — on iOS the slider is shown at MAX, disabled + dimmed (WebKit ignores element volume; hardware buttons control loudness); autoplay `NotAllowedError` is caught.
- **CORS:** every station's server must send `Access-Control-Allow-Origin` — playback, ICY metadata and *Test Stream* all make cross-origin requests (the `<audio>` tag uses `crossOrigin="anonymous"` for the visualizer). Streams without CORS headers fail to play entirely.
- **Stations:** persisted list in `localStorage` (see keys below). Add / Edit (form with *Test Stream*), reorder, Remove (5 s **UNDO**), and a "set default" star.
- **Fallback station:** `1.FM - Costa Del Mar Chillout` is seeded (**and pinned as DEFAULT**) on the first run only — afterwards it is an ordinary station; the only hard rule is that the app always keeps at least one station.
- **Playlists:** copied from your own YouTube account into a persistent **Saved Playlists** window — tap an entry to append its stations to your STATIONS list (SYNC FROM YOUTUBE button, per-entry local delete).
- **Media Session API** metadata + playback handlers.

## How to run

Just open the file:

```bash
# from this directory
xdg-open index.html        # or: open index.html  (macOS) / double-click
```

Or serve it locally if you prefer:

```bash
python3 -m http.server 8080    # then visit http://localhost:8080/index.html
```

## Playlists — the Saved Playlists window

Click **PLAYLISTS** to open the **Saved Playlists** window. It shows the playlists synced from your YouTube account — empty on the first start or when every entry has been deleted. Opening the window never starts a sign-in.

1. **Sync from YouTube (online).** The button uses Google Identity Services with the `youtube.readonly` scope (client ID is configured in `index.html`) and saves **every unlisted playlist whose title starts with** the prefix:

   ```
   OnlineRadioPlayer)
   ```

   * **Tap/click an entry** to append its stations (the playlist description) to your STATIONS list — no second network call; imports merge by `id`, so repeats never duplicate.
   * The **trash icon** deletes an entry locally; it comes back on the next sync (deleting here never touches YouTube or already-imported stations).
   * **Reset to Default** also empties this window (the batched UNDO restores it).
2. **Paste description (offline).** Paste a playlist description in the strict `v:1` format below and click **Import Pasted**.

### Station-pack description format (strict)

Line 1 must be exactly `v:1`; line 2 must be the exact header; each following line is `|`-separated (5+ columns):

```
v:1
# id | name | stream_url | genre | image_url | tags
1fm-costa-del-mar | 1.FM - Costa Del Mar Chillout | https://strm112.1.fm/costadelmarchillout_mobile_mp3 | chillout | https://ie.radio.net/300/costadelmar.png |
```

Rules: `id`/`name`/`stream_url` are required; `id` must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` (letters, digits, `-`, `_`, `.`, max 64); `stream_url` must be `http(s)`; `tags` optional (comma-separated, or `none`); `image_url`/`genre` optional. Imports **merge by `id`** (same id → replace — including the seeded fallback row — new id → add), so repeated imports never duplicate a station.

## localStorage keys (`orp_`-prefixed only)

| Key                | Purpose                                        |
|--------------------|------------------------------------------------|
| `orp_stations`     | The station list (array)                       |
| `orp_playlists`    | Saved Playlists window store (synced playlists with descriptions) |
| `orp_default_id`   | Pinned default station id                      |
| `orp_last_station` | Last-played station id (boot selection)        |
| `orp_hidden`       | Recently removed stations (UNDO)               |
| `orp_volume`       | Last volume (0–1)                              |
| `orp_sync_time`    | Last sync-from-YouTube timestamp (shown in the Saved Playlists window) |
| `orp_shuffle_mode`  | Shuffle mode minutes (0 / 5 / 10 / 30 / 60)   |

The app **never** calls `localStorage.clear()` and only ever reads/writes `orp_*` keys.

## Hard constraints

- Single self-contained `index.html` (CSS via Tailwind CDN, no JS bundles, no backend).
- All persistence under `orp_*` keys; `localStorage.clear()` is never called.
- The app always keeps at least one station (the seeded `1.FM` fallback guarantees a playable first start).
