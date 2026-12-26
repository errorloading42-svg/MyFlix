# MyFlix

**Your movies and shows. One bench. Yours.**

MyFlix is a Windows desktop app for your own movie and series library and an Online streaming catalog — in a single self-contained `MyFlix.exe`. Put it in a folder, run it, and keep your library, downloads and settings right beside it. No Python or Node install, no account required.

![MyFlix Home](docs/screenshots/home.webp)

## Download and install

1. Open the [latest release](https://github.com/errorloading42-svg/MyFlix/releases/latest).
2. Download `MyFlix.exe` (Windows x64).
3. Put it in its own writable folder and double-click it.

MyFlix keeps its data next to the executable:

- `data\` — database, posters, artwork and settings
- `media\` — your local movies and shows, plus `media\Downloads` for downloaded files

**Requirements:** Windows 11 and the Microsoft Edge WebView2 runtime (included with Windows 11; if it is missing, install it from Microsoft). A free TMDB API key is optional and enables richer metadata, posters and search — add it in Settings.

## What's inside

### Online catalog

Browse a catalog of movies and shows, search titles, inspect seasons and episodes, and start playback in the built-in player — HLS streams and embed players (including VSEmbed), with bounded stalls and automatic failover to the next source when a stream or embed playhead stops advancing.

![Online catalog](docs/screenshots/online.webp)

Each title has a detail view with poster, overview, rating, genres, season and episode picker, source selection, and Play / Download / Auto-download actions.

![Online series detail](docs/screenshots/online-detail.webp)

### Local library

Point MyFlix at your folders and it scans movies and series, groups episodes by season, pulls descriptions from TMDB, and tracks what you have watched. Grids, filters, sorting and genre chips keep a larger library manageable.

![Movies library](docs/screenshots/movies.webp)

![Series library](docs/screenshots/series.webp)

Open any title to see its artwork, metadata, cast and episode list — with resume progress and one-click playback.

![Series detail](docs/screenshots/series-detail.webp)

### Player

The built-in player streams local files with resume support, remembers where you stopped, handles multiple audio tracks and subtitles, and moves to the next episode when you finish one.

![Player](docs/screenshots/player.webp)

### Downloads and auto-downloads

Save files for offline watching straight from the Online catalog, or paste a direct video URL. A bandwidth cap keeps downloads from choking your connection; queued jobs can be paused, resumed and reordered. Subscribe to a show with Auto-download and new episodes land automatically.

![Downloads](docs/screenshots/downloads.webp)

### History

Continue watching picks up exactly where you left off, with separate tabs for in-progress and already watched titles. Search, filter by movie or series, and resume with one click.

![History](docs/screenshots/history.webp)

### Profiles, Account and Sync

Keep separate local profiles for everyone in the house — each profile has its own watch history, resume points and episode progress. Optionally sign in to sync watch history and episode progress across your devices; local files stay local and guests on LAN or Host viewers remain guest-only.

![Profile, Account and Sync](docs/screenshots/profile.webp)

### Settings and tools

Set your TMDB key and language, choose media folders and the download folder, tune Online playback preferences, enable the ad-block Shield in the desktop app, and check optional tools such as yt-dlp (streaming page URLs) and ffmpeg (converting or merging downloads).

![Settings](docs/screenshots/settings.webp)

## Updates

MyFlix checks the signed update manifest at launch and periodically while the app stays open (about every 15 minutes, with jitter and backoff after errors):

`https://github.com/errorloading42-svg/MyFlix/releases/latest/download/latest.json`

Update status appears in the app footer and sidebar with **Check now**, **Download / Verify** and **Restart now** actions, plus a ready-to-restart prompt when a download is staged. Interrupted downloads resume, and a new version is installed only after the manifest signature and executable SHA-256 are verified. It is applied when the app is idle (or on restart), leaving your `data\` and `media\` folders untouched.

**v1.2.11** fixes Host playback on PlayStation 4 and older console/TV browsers. Tokenised Host links opened on a PS4 now return a plain server-rendered HTML library page with title cards, posters, video controls, subtitles and direct stream links (no ES modules or client scripts required), while other non-module browsers redirect to `/legacy` with their share token intact. Top-level Host errors are always readable HTML: a missing token shows "Share link required" and an old or wrong token shows "Share link expired or invalid", with steps to copy the full `?host=...` link or QR from the PC Host panel; `/api/*` stays JSON and token-gated, and Host remains read-only for LAN guests. Host snapshots its LAN addresses at start so shared links survive adapter or DHCP changes, accepts trailing-dot Host headers, and limits tokenless public shell access to existing real files ? missing or traversal `/scripts`, `/styles`, `/fonts`, `/assets` and `/vendor` paths return 403/404 instead of an app or library page. The v1.2.10 tokenised localhost link, plain-HTTP Host and older-browser fallbacks, the v1.2.9 uncapped Online search and 943-title keyless catalog seed, the v1.2.8 VSEmbed source, the v1.2.7 iframe playhead-stall failover and the v1.2.6 update reliability work are included. The current release is **v1.2.11** ? see the [Releases page](https://github.com/errorloading42-svg/MyFlix/releases) for the download and release notes.

## Troubleshooting

- **Blank window or won't open** — install the Edge WebView2 runtime, then launch `MyFlix.exe` again.
- **No posters or descriptions** — add a free TMDB API key in Settings and refresh metadata.
- **Streaming-site URLs fail in Downloads** — those need the optional yt-dlp tool; direct `.mp4`, `.mkv`, `.webm` and `.mov` URLs work without it.
- **A download won't play or is missing audio** — install ffmpeg/ffprobe from Settings; browser-friendly MP4 (H.264 + AAC) plays everywhere.
- **Folder permissions** — run MyFlix from a folder you can write to; database and media paths are stored relative to the app folder where possible.
