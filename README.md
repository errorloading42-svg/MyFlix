# MyFlix

MyFlix desktop app release feed (latest.json + MyFlix.exe)

MyFlix is a Windows desktop app for your own movie and series library. It streams local video with range requests and resume, organizes movies and shows, pulls artwork and metadata from TMDB, and adds an Online catalog with HLS playback, downloads and subscriptions. The app is a single self-contained `MyFlix.exe`; no separate Python or Node install is needed.

## Download and install

1. Open the [latest release](https://github.com/errorloading42-svg/myflix-updates/releases/latest).
2. Download `MyFlix.exe`.
3. Put it in its own folder and double-click it. MyFlix keeps its library, `data\` and `media\`, next to the exe.

Windows 11 and the Microsoft Edge WebView2 runtime are required for the native desktop window.

## Automatic updates

MyFlix updates itself from this repository's release feed:

- On launch, the app reads the signed `latest.json` manifest from the newest release.
- It verifies the manifest's Ed25519 signature and checks the published SHA-256 and file size.
- A newer version is downloaded and verified before it replaces `MyFlix.exe`.
- The update installs automatically at the 45-second idle gate, or immediately when you choose **Restart now**.
- Your library, watch history and settings stay in place across updates.

The current release is **1.2.5**. The app checks this feed automatically; manual downloads always come from [Releases](https://github.com/errorloading42-svg/myflix-updates/releases).

## What's new in 1.2.5

- **Next-episode playback recovery:** fixed an infinite spinner when a next episode's HLS stream parsed its manifest or reported a duration but never delivered a playable segment. A 16-second stall watchdog now fails over to the next source instead of waiting forever.
- **Bounded stream resolution:** play and detail requests time out after 20 seconds even when another request is canceled, stale episode requests can no longer mount over a newer selection, and a failed next-episode resolve closes the ended player and shows the error on the title page with the source picker ready.
- **Blocked or failed autoplay:** the spinner is hidden and a press-play/retry message is shown instead of leaving the loading overlay up.
- **Episode range fixes carried from 1.2.4:** season and episode lists load through the keyless TVMaze fallback when no TMDB key is configured, season switching loads the chosen season's episodes, and next-episode selection respects known episode counts and rolls to the next season only when one exists.

## Release feed layout

Each release tag (`v1.2.5`, etc.) carries:

| Asset | Purpose |
| --- | --- |
| `latest.json` | Signed update manifest with version, download URL, SHA-256, size, release notes and Ed25519 signature. |
| `MyFlix.exe` | The Windows desktop executable for that version. |

The stable manifest URL is:

`https://github.com/errorloading42-svg/myflix-updates/releases/latest/download/latest.json`

Release history is available on the [Releases page](https://github.com/errorloading42-svg/myflix-updates/releases). Older tags remain downloadable for rollback and reference; installed apps always follow the newest release.
