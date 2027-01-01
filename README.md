<div align="center">
  <img src="assets/groove_bubble_disc.png" alt="Groove Bubble Vinyl Emblem" width="88" />
  <br />
  <img src="assets/groove_bubble_wordmark.png" alt="Groove Bubble — Hi-Fi Stereo Deck - Model 77" width="440" />

  <h3>Hi-Fi Stereo Deck — Model 77</h3>
  <p><em>Ad-free music, FM stations, podcasts, and audiobooks in a lightweight 1970s hi-fi stereo deck for Windows &amp; Android.</em></p>

  <p>
    <a href="https://github.com/FlyFil321/groove-bubble-releases/releases/latest/download/GrooveBubble-Windows-v1.0.3.zip"><strong>Download for Windows (.zip)</strong></a>
    &nbsp;&nbsp;•&nbsp;&nbsp;
    <a href="https://github.com/FlyFil321/groove-bubble-releases/releases/latest/download/GrooveBubble-v1.0.1.apk"><strong>Download for Android (.apk)</strong></a>
    &nbsp;&nbsp;•&nbsp;&nbsp;
    <a href="https://github.com/FlyFil321/groove-bubble-releases/releases"><strong>All Releases</strong></a>
  </p>
</div>

---

## Highlights

* **Lightweight & Standalone:** Portable Windows `.exe` (zero Python or FFmpeg setup, zero Electron bloat) paired with a native Android `.apk` featuring background playback, lock-screen controls, and built-in voice commands.
* **Clean, Ad-Free Audio:** Streams ad-free and prefers explicit/studio cuts while preserving remixes, remasters, live recordings, and acoustic versions.
* **Discovery & Stereo FM Tuner:** Weekly Discovery, personalized For You recommendations (Deezer related artists + soft-decay anti-clumping), 12 FM Tuner Stations with endless autoplay, and custom mood/genre mixes.
* **Library & Imports:** Like/Dislike taste tuning, public Spotify playlist URL import, Amazon Music CSV/clipboard import (with flexible headers), and 1-tap `groove_bubble_sync.json` cross-device sync.
* **Spoken Word & Hi-Fi Extras:** Podcasts (RSS + iTunes search + resume timestamps), Audiobooks (LibriVox + local `.mp3`, `.m4b`, `.m4a`, `.ogg`, `.flac`), 5-band persistent Vintage EQ, LRCLIB synced lyrics, pop-out miniplayer, and Fullscreen adaptive album-art wave visualizer.
* **Privacy-First:** No accounts, no tracking, zero cloud storage — all playlists, likes, history, and databases stay strictly on your own device.

---

## Install & First-Run Tips

### Windows (`GrooveBubble-Windows-v1.0.3.zip`)
1. Download **[GrooveBubble-Windows-v1.0.3.zip](https://github.com/FlyFil321/groove-bubble-releases/releases/latest/download/GrooveBubble-Windows-v1.0.3.zip)** and unzip it anywhere (keep the entire `GrooveBubble` folder together).
2. Run **`Create Desktop Shortcut.bat`** (optional) or double-click **`GrooveBubble.exe`** to launch.
3. **Windows SmartScreen note:** Because this is an unsigned portable app, Windows may show a *"Windows protected your PC"* prompt on first launch — click **More info** → **Run anyway**.
4. **Local data:** Your library database (`groove_bubble.db`), logs, `.env`, and `media/` are stored under **`%LOCALAPPDATA%\GrooveBubble\`** (with automatic one-time migration if upgrading from an older folder), so replacing the app folder during updates never touches your playlists or likes.

### Android (`GrooveBubble-v1.0.1.apk`)
1. Download **[GrooveBubble-v1.0.1.apk](https://github.com/FlyFil321/groove-bubble-releases/releases/latest/download/GrooveBubble-v1.0.1.apk)** on your phone (or open it from Google Drive).
2. Tap the `.apk` file and allow **"Install unknown apps"** for your browser or Files app if prompted, then tap **Install**.
3. **Permissions:** Microphone permission is only requested if you tap the voice-command mic button.
4. **Sample voice commands:**
   * `"play <song or artist>"`
   * `"next"` / `"previous"` / `"pause"` / `"resume"`
   * `"like this song"` / `"dislike this song"`
   * `"sleep timer 30 minutes"`

---

## Quick Reference

### Windows Keyboard Shortcuts
| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `ArrowLeft` / `ArrowRight` | Seek backward / forward |
| `F` | Toggle Fullscreen Now-Playing |
| `Esc` | Exit Fullscreen / close drawer |

### Stream Format: Opus vs. MP3
* **Opus (160k):** Closest to native stream quality with crisp detail and low bandwidth.
* **MP3 (192k / 320k):** Universal compatibility across older audio setups and browsers.

### Updating & Cross-Device Sync
* **Built-in Update Checks:** Both Windows and Android silently check [`version.json`](https://github.com/FlyFil321/groove-bubble-releases/releases/latest/download/version.json) at most once every 24 hours (offline-safe) and notify you when a newer release is available. Windows also includes a built-in sidecar `yt-dlp.exe` auto-updater.
* **Cross-Device Sync (`groove_bubble_sync.json`):**
  * **Private to your account:** Each person uses their own `groove_bubble_sync.json` file in their own Google Drive (or any folder/cloud drive they pick). Nothing is uploaded to a shared server, and libraries never mix unless you intentionally share a file.
  * **Windows:** Open the Import drawer → Device Sync → Export Sync / Import Sync.
  * **Android:** Open Library → tap the Export / Import sync icons to save or load `groove_bubble_sync.json` via Google Drive.
  * **What syncs:** Playlists (with track order), likes, dislikes, listening history, subscribed podcasts, saved audiobooks, and spoken-word resume points, merged by timestamp so changes from both devices survive.
  * **What stays local:** Downloaded audiobook files, EQ/speed/visualizer settings, caches, and API keys.

### What's Included & Checksums
Each release publishes four clean artifacts:
* `GrooveBubble-Windows-v1.0.3.zip` — Portable Windows desktop app (`GrooveBubble.exe`, bundled FFmpeg/FFprobe, shortcut helper)
* `GrooveBubble-v1.0.1.apk` — Standalone Android app
* [`version.json`](https://github.com/FlyFil321/groove-bubble-releases/releases/latest/download/version.json) — Machine-readable release manifest with **SHA-256 checksums** for both downloads
* `INSTALL.txt` — Offline quick-start guide
