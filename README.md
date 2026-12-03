# AssetRaider Desktop

**A music player and WAV recorder for your Udio + Suno collection, on Windows, macOS and Linux.** Browse your library, listen from the app and save selected tracks locally.

![AssetRaider music library artwork](docs/assets/music-library-hero.png)

[Download website](https://mysticalg.github.io/AssetRaider-Desktop/) · [Mac/Linux downloads](https://github.com/mysticalg/AssetRaider-Desktop/releases/tag/v0.4.9-beta.1) · [Windows downloads](https://github.com/mysticalg/AssetRaider-Desktop/releases/tag/v0.3.12-beta.1) · [Report a problem](https://github.com/mysticalg/AssetRaider-Desktop/issues)

## macOS and Linux — 0.4.9 beta

- **Mac:** macOS 14+, Apple Silicon or Intel, Google Chrome. Extract the matching ZIP and move AssetRaider.app to Applications. Recording uses ScreenCaptureKit with the standard Screen & System Audio Recording permission. Builds are ad-hoc signed but **not Apple notarized**; Gatekeeper may block opening downloaded apps.
- **Linux:** x86-64 Ubuntu 22.04+ or a comparable X11/XWayland desktop, native Google Chrome, PulseAudio/PipeWire-Pulse and `pulseaudio-utils`. Extract and launch `AssetRaider/AssetRaider`, or run `bash AssetRaider/install.sh`. Recording uses a dedicated silent sink, separate from normal desktop audio.
- Native builds and launch/data/Playwright-driver checks run on all three targets. Linux's real audio capture and rendered interface are also checked. Interactive Mac audio permission/capture and full signed-in site queues remain unverified.

See the [Mac/Linux installation and build guide](crossplatform/README.md). Keep the computer awake while recording. No separate .NET runtime is required.

## Windows — 0.3.12 beta

Requires **Windows 11 x64 and Google Chrome**. The .NET runtime is included.

- **Installer:** download `AssetRaider-0.3.12-Setup.exe` from Releases, run it, then open AssetRaider from the Start menu. Installs for your Windows account without administrator access.
- **Portable:** download `AssetRaider-0.3.12-Windows-x64.zip`, extract the entire ZIP and run `AssetRaider.exe`. Keep all extracted files together, including `.playwright`.

This is an **unsigned public beta**. Windows may display an unknown-publisher warning. Review the source or build it yourself if you prefer. SHA-256 checksums accompany each release.

## Library views and player

Choose **List** or **Grid** and **Small**, **Medium** or **Large** artwork. Covers preserve their proportions. The list includes **Created**, **Released**, **Suno version** and **Full prompt** columns; scroll horizontally to see them. Use **Full prompt / copy** to read and copy complete style, lyrics/generation and excluded-style text. Missing release dates show **—**; they are not inferred from creation dates.

Click **Play** beside a track. Pause, seek, Next, Shuffle and Repeat work while the dedicated Chrome window stays minimized. **Play** stops a running or paused scan and keeps the tracks already found. Recording stops preview playback first.

## Screenshots

Windows 0.3.9 with demo tracks and example metadata. Click the images in the [website gallery](https://mysticalg.github.io/AssetRaider-Desktop/#screenshots) to enlarge them.

![AssetRaider artwork grid with demo tracks](docs/assets/screenshots/windows-grid.jpg)

[List view](docs/assets/screenshots/windows-list.jpg) · [Artwork grid](docs/assets/screenshots/windows-grid.jpg) · [Full prompt viewer](docs/assets/screenshots/windows-prompt.jpg)

## Use

1. Choose **Udio** or **Suno**. Click **Sign in (normal Chrome)** and sign in in the separate window. Close that window when finished.
2. Click **Open library / filters**. Suno opens your `/me` library. Choose site filters, then click **Scan library**. Type a name to filter scanned tracks, or press **Find in library** to search Suno directly.
3. Choose tracks or **Select all**, choose a save folder, then **Record selected as WAV**.

Recordings are 48 kHz, 16-bit stereo PCM WAV, about 11 MB per minute. Recording happens at normal playback speed. Keep the dedicated Chrome window open and unmuted; it can be behind other windows. Finished recordings are tracked locally so a queue can be resumed.

These WAVs contain playback audio. They are not original studio masters or native service WAV exports; conversion does not improve source quality. Use with audio you have permission to record. AssetRaider is independent of Udio and Suno.

## Beta status

Version 0.3.12 fixes individual track checkboxes during active and paused library scans. Select all and Select none are also available while scanning. Selected tracks survive scan refreshes, and recording keeps selection locked. The 0.3.11 Suno playback repair is included.

Version 0.3.11 fixes Suno playback when both the cover overlay and the main song action expose a Play button. Live Suno checks verified audible preview with EQ, pause/resume, seeking, completion, replay and recording samples from two songs. Existing settings, sign-ins and recordings are preserved. See [Windows release notes](desktop/RELEASE_NOTES.md).

Version 0.3.10 added a responsive eight-band playback EQ with a manual ±12 dB gain slider, five visualizer styles, selectable target frame rates (60 FPS by default), and automatic audio setting persistence. Search offers a tag/genre filter and debounced Suno web-form name searches, preserving all results Suno returns even when the titles differ. WAV recordings retain the source audio.

Version 0.3.9 adds fitted Small/Medium/Large artwork, List/Grid views, creation/release dates, Suno model versions and a full prompt viewer with copying. It includes in-app playback, seeking, Next, Shuffle, Repeat, buffering feedback and a live audio spectrum, plus selection-header toggling and Song/Length/Status sorting. Playing a track stops an active or paused scan and keeps the results. Source codec, approximate bitrate, sample rate and channel detection remain available; unknown bitrate is omitted. It keeps the waveform icon and refreshed layout. It includes the fix for Suno animated covers being mistaken for a different song player and improves stop/retry cleanup. It includes Suno library search, name filtering, Pause/Resume scan and Clear scanned list. It keeps **Record again (new copy)**, displays existing saved paths, and separates skipped files from new recordings. It includes Suno support and fixes the Udio `Return type mismatch ... ScrollState` error by explicitly converting structured browser results. Automated player/library tests, app launch/data checks and installer extraction/removal checks pass. The native Windows audio capture self-test has also been exercised locally. **Suno recording on Windows was confirmed working by a user on 11 October 2026.** A complete signed-in recording queue on both services has not yet been verified. Site changes, login restrictions or playback conditions may require fixes.

Please include your app version, operating system version, chosen site and the error text in issue reports. Do not upload passwords, cookies, browser profile folders or private recordings.

## Privacy and uninstall

The app uses separate local Chrome profiles. You sign in directly on each service; it does not import your usual browser profile. There is no AssetRaider server, account, analytics or upload step. Chrome still connects to Udio/Suno and their sign-in providers normally. Recording mode uses a loopback-only local browser control connection. The microphone is not used.

Uninstall through Windows **Installed apps → AssetRaider Desktop**. Recordings and sign-in profiles are retained. The installer helper is retained in `%LOCALAPPDATA%\AssetRaiderInstaller`; after uninstall finishes, that folder may be removed manually. Portable copies can be removed by deleting their extracted app folder. Full usage details: [desktop/README.md](desktop/README.md).

**Scan controls:** Pause/Resume keeps the current position while the app stays open. Clear scanned list stops the scan and removes results without deleting WAVs. Select all and recording apply only to currently visible matches. Change site filters between scans. [Detailed scanning guide](desktop/README.md#library-scanning-and-track-name-search).

## Build and test

Use Windows, the .NET 10 SDK, and Node.js 24 for JavaScript tests:

```powershell
npm ci
npm test
./scripts/build-release.ps1
$check = Start-Process ./output/releases/AssetRaider-0.3.12-Setup.exe -ArgumentList '--verify-install', 'C:\Temp\assetraider-installer.json' -Wait -PassThru
Get-Content C:\Temp\assetraider-installer.json
```

Release artifacts and SHA-256 checksums are written to `output/releases`. No signing certificate is configured. `--verify-install` extracts into a temporary owned folder, checks the bundled app and removes that extraction; it does not change your installed application. See the desktop README for the optional real audio self-test.

## License

MIT — see [LICENSE](LICENSE). Third-party notices are in [desktop/licenses](desktop/licenses) and the packaged `.playwright` directory.

## Source quality

During recording, the source-quality readout shows the codec, approximate stream bitrate, sample rate and channels reported by Chrome for the selected audio player. For example: `MP3 · ~97.9 kbps · 44.1 kHz · stereo`. The `~` bitrate may include headers/container overhead and is not an exact encoder setting. Video or multiple-audio-track resources do not receive an audio bitrate estimate. Unknown values are not inferred from the 48 kHz / 16-bit WAV output.

Measurements are saved in the existing completed-track history. Older recordings without source metadata show unknown when skipped. Library scanning does not play every track to probe its quality. Stream URLs are not saved. Validation includes isolated Chrome playback of a generated 96 kbps / 44.1 kHz MP3, source-player matching, metadata changes and history preservation.

[Buy me a coffee](https://buymeacoffee.com/dhooksterm)

Donate with crypto — Solana (SOL): `G7UcLGoFL8fMuJk1D2eHBCtX8sLYedLZygg4kmK9Kwuw`
