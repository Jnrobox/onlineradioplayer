# Online Radio Player

A **single-file, offline-capable live internet-radio player**. Open `index.html` in any modern browser — no build step, no backend, no bundler.

- **Stack:** Vanilla JS (ES6) + Tailwind (CDN). Everything lives in `index.html`.
- **Now-playing:** ICY in-band metadata (`Icy-MetaData: 1`, `icy-metaint` byte-window, `StreamTitle='…'`) polled every **5 s**; 2-strike → "unavailable" fallback.
- **Visualizer:** 5 bars driven by a Web Audio `AnalyserNode` (`fftSize 256`) sampled by a ~66 ms `setInterval` driver (not `requestAnimationFrame` — iOS throttles rAF), with an animated sine-wave fallback whenever the analyser is unavailable or suspended (iOS).
- **Shuffle / Next / Prev / Volume** — on iOS the slider is shown at MAX, disabled + dimmed (WebKit ignores element volume; hardware buttons control loudness); autoplay `NotAllowedError` is caught.
- **CORS:** every station's server must send `Access-Control-Allow-Origin` — playback, ICY metadata and *Test Stream* all make cross-origin requests (the `<audio>` tag uses `crossOrigin="anonymous"` for the visualizer). Streams without CORS headers fail to play entirely.
- **Stations:** persisted list in `localStorage` (see keys below). Add / Edit (form with *Test Stream*), reorder, Remove (5 s **UNDO**), and a "set default" star.
- **Fallback station:** `1.FM - Costa Del Mar Chillout` is seeded on first run, is the DEFAULT, and **cannot be removed**.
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

## Importing a station pack (Playlists)

Two paths, both in the **Playlists** modal:

1. **YouTube (online).** The app uses Google Identity Services with the `youtube.readonly` scope (client ID is configured in `index.html`). It lists only **unlisted** playlists whose title starts with the prefix:

   ```
   OnlineRadioPlayer)
   ```

   Click a playlist to import it.
2. **Paste description (offline).** Paste a playlist description in the strict `v:1` format below and click **Import Pasted**.

### Station-pack description format (strict)

Line 1 must be exactly `v:1`; line 2 must be the exact header; each following line is `|`-separated (5+ columns):

```
v:1
# id | name | stream_url | genre | image_url | tags
1fm-costa-del-mar | 1.FM - Costa Del Mar Chillout | https://strm112.1.fm/costadelmarchillout_mobile_mp3 | chillout | https://ie.radio.net/300/costadelmar.png |
```

Rules: `id`/`name`/`stream_url` are required; `id` must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` (letters, digits, `-`, `_`, `.`, max 64); `stream_url` must be `http(s)`; `tags` optional (comma-separated, or `none`); `image_url`/`genre` optional. Imports **merge by `id`** (same id → replace, new id → add); a row importing the built-in fallback-station id (`1fm-costa-del-mar`) is skipped — the fallback cannot be replaced by an import (edit it in the form instead).

## localStorage keys (`orp_`-prefixed only)

| Key                | Purpose                                        |
|--------------------|------------------------------------------------|
| `orp_stations`     | The station list (array)                       |
| `orp_default_id`   | Pinned default station id                      |
| `orp_last_station` | Last-played station id (boot selection)        |
| `orp_hidden`       | Recently removed stations (UNDO)               |
| `orp_volume`       | Last volume (0–1)                              |
| `orp_sync_time`    | Last playlists-fetch timestamp (persisted, shown in the Playlists modal) |
| `orp_shuffle_mode`  | Shuffle mode minutes (0 / 5 / 10 / 30 / 60)   |

The app **never** calls `localStorage.clear()` and only ever reads/writes `orp_*` keys.

## Hard constraints

- Single self-contained `index.html` (CSS via Tailwind CDN, no JS bundles, no backend).
- All persistence under `orp_*` keys; `localStorage.clear()` is never called.
- The `1.FM` fallback station always exists and cannot be removed.
