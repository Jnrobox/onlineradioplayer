# Online Radio Player

A **single-file, offline-capable live internet-radio player**. Open `src/index.html` in any modern browser — no build step, no backend, no bundler.

- **Stack:** Vanilla JS (ES6) + Tailwind (CDN). Everything lives in `src/index.html`.
- **Now-playing:** ICY in-band metadata (`Icy-MetaData: 1`, `icy-metaint` byte-window, `StreamTitle='…'`) polled every **5 s**; 2-strike → "unavailable" fallback.
- **Visualizer:** 5 bars driven by a Web Audio `AnalyserNode` (`fftSize 256`) in a `requestAnimationFrame` loop, with a CSS sine-wave fallback when `AudioContext` is unavailable.
- **Shuffle / Next / Prev / Volume** — volume is hidden on iOS (UA sniff) and autoplay `NotAllowedError` is caught.
- **Stations:** persisted list in `localStorage` (see keys below). Add / Edit (form with *Test Stream*), reorder, Remove (5 s **UNDO**), and a "set default" star.
- **Fallback station:** `1.FM - Costa Del Mar Chillout` is seeded on first run, is the DEFAULT, and **cannot be removed**.
- **Media Session API** metadata + playback handlers.

## How to run

Just open the file:

```bash
# from this directory
xdg-open src/index.html        # or: open src/index.html  (macOS) / double-click
```

Or serve it locally if you prefer:

```bash
python3 -m http.server 8080    # then visit http://localhost:8080/src/index.html
```

## Importing a station pack (Playlists)

Two paths, both in the **Playlists** modal:

1. **YouTube (online).** The app uses Google Identity Services with the `youtube.readonly` scope (client ID is configured in `src/index.html`). It lists only **unlisted** playlists whose title starts with the prefix:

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

Rules: `id`/`name`/`stream_url` are required; `stream_url` must be `http(s)`; `tags` optional (comma-separated, or `none`); `image_url`/`genre` optional. Imports **merge by `id`** (same id → replace, new id → add).

## localStorage keys (`orp_`-prefixed only)

| Key             | Purpose                              |
|-----------------|--------------------------------------|
| `orp_stations`  | The station list (array)             |
| `orp_default_id`| Pinned default station id            |
| `orp_hidden`    | Recently removed stations (UNDO)     |
| `orp_volume`    | Last volume (0–1)                    |
| `orp_sync_time` | Last playlist import timestamp       |

The app **never** calls `localStorage.clear()` and only ever reads/writes `orp_*` keys.

## Hard constraints

- Single self-contained `src/index.html` (CSS via Tailwind CDN, no JS bundles, no backend).
- All persistence under `orp_*` keys; `localStorage.clear()` is never called.
- The `1.FM` fallback station always exists and cannot be removed.
