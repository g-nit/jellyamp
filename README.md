<div align="center">

<img src="assets/icon-1024.png" width="112" alt="Jellyamp logo">

# Jellyamp

**A beautiful, fast music player for your Jellyfin server.**
Radios, mixes, gapless playback, crossfades, loudness leveling, lyrics and offline listening, on every platform.

[![Latest release](https://img.shields.io/github/v/release/g-nit/jellyamp?sort=semver&label=release&color=8b5cf6)](https://github.com/g-nit/jellyamp/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/g-nit/jellyamp/total?color=0ea5e9)](https://github.com/g-nit/jellyamp/releases)
[![Jellyfin 10.9+](https://img.shields.io/badge/Jellyfin-10.9%2B-AA5CC3?logo=jellyfin&logoColor=white)](https://jellyfin.org)

[![Windows](https://img.shields.io/badge/Windows-x64%20%7C%20ARM64-0078D4?logo=windows&logoColor=white)](#windows)
[![macOS](https://img.shields.io/badge/macOS-Intel%20%7C%20Apple%20Silicon-000000?logo=apple&logoColor=white)](#macos)
[![Linux](https://img.shields.io/badge/Linux-deb%20%7C%20rpm%20%7C%20AppImage-FCC624?logo=linux&logoColor=black)](#linux)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](#android)
[![Docker](https://img.shields.io/badge/Docker-multi--arch-2496ED?logo=docker&logoColor=white)](#docker)

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-ffdd00?logo=buymeacoffee&logoColor=000&style=for-the-badge)](https://buymeacoffee.com/gnit)

</div>

![Jellyamp - your Jellyfin music, beautifully played](assets/hero.jpg)

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshot-now-playing.png" alt="Now playing with synced lyrics"><br><sub>Now playing with synced lyrics</sub></td>
    <td width="50%"><img src="assets/screenshot-album.png" alt="Album page"><br><sub>Album page</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshot-radios.png" alt="Radio and mixes"><br><sub>Radio &amp; mixes</sub></td>
    <td width="50%"><img src="assets/screenshot-settings.png" alt="Settings"><br><sub>Settings, with search</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshot-welcome.png" alt="First-time setup"><br><sub>First-time setup</sub></td>
    <td width="50%"><img src="assets/screenshot-compact.png" alt="Compact player"><br><sub>Android layout: three separate screens</sub></td>
  </tr>
</table>

<sub>Album art in the screenshots is made-up demo artwork.</sub>

---

## Contents
- [Screenshots](#screenshots)
- [Features](#features)
- [Download & install](#download--install)
- [Requirements](#requirements)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Support the project](#support-the-project)
- [License](#license)

## Features

### 🎧 Playback
- **Gapless playback**: a two-deck audio engine hands over to the next track a few milliseconds before the end
- **Crossfade** (0–12 s) with **Smart fades**: consecutive album tracks stay gapless, everything else crossfades
- **Loudness leveling** using Jellyfin's own loudness analysis (Track / Album / Auto), with a limiter to prevent clipping
- **10-band equalizer** with presets and a pre-amp
- **Visualizers** (spectrum and waves) behind the Now Playing screen
- **Time-synced lyrics**: tap a line to jump to it. On phones, tap the album cover to show them
- Streaming quality from original/lossless down to 96 kbps
- Drag-to-reorder queue, play next / add to queue, shuffle, repeat all / one
- **Clear Up Next** empties the rest of the queue but keeps the current song playing
- Your queue and position come back when you reopen the app
- If a format won't play directly, Jellyamp automatically asks the server for an MP3 version
- **Sleep timer**: stop after 15–90 minutes (the music fades out gently) or at the end of the current track
- **Quick skip** buttons to jump back and forward inside a track (5–60 s), great for long mixes and audiobooks
- **Playback speed** from 0.75× to 1.5× without changing the pitch

### 📻 Radios & mixes
- **Library Radio**: a smart shuffle that spaces out artists
- **Deep Cuts**: unplayed tracks by the artists you play most
- **Forgotten Favorites**: music you loved but haven't heard lately
- **Time Travel Radio**: every decade from the 50s to the 20s
- **Genre**, **artist**, **album** and **track radio**
- **Mix Builder**: pick a few artists and get one endless blended mix
- **Guest DJ**: slips related tracks into whatever you're playing, in 6 styles: Kindred spirits, Back catalog, Double shot, Crate digger, Old flames and Wildcard
- **Keep the music going**: when the queue ends, similar music keeps playing

### 📚 Library
- Home with Stations, Recently Played, Recently Added, Most Played, Loved, Rediscover and Random Picks
- Artists, Albums (7 sort orders), Tracks, Playlists and Genres with infinite scrolling
- Artist pages with popular tracks, albums, singles & EPs, appears on, similar artists and bio
- Album pages with disc grouping, audio-quality badge (e.g. FLAC 24/96), more by the artist, similar albums
- Love tracks, albums and artists; create playlists and add to them
- **Menus for every track, album and artist**, with the cover and title on top: Play, Track Radio, Play Next, Add to… (queue, a new or existing playlist), Go to Album, Go to Artist, Love and Download
- Colors from the album art drive the backgrounds and accents

### 🎨 Look & feel
- **Themes**: Dark, Black (OLED), Light or White, or follow your system's light/dark setting
- Make text smaller or bigger, and choose small, medium or large album covers
- Background style behind the player: moving colors, still colors or plain
- Choose what the player shows: audio-quality badge, album year, volume slider
- A **Settings** screen with clear categories, a description for every setting, and a search box that finds any setting

### 📴 Offline & casting
- **Download** albums, playlists or tracks (original file or a smaller transcode) and play them with no connection
- Switches to offline mode automatically when the server can't be reached
- **Prefer downloaded copies** even when you're online, and a separate streaming quality for mobile data (Android)
- **Play on another device**: send your queue to any Jellyfin player (TV, phone, browser) and control it from Jellyamp
- **Be a cast target**: other Jellyfin apps can play to and control Jellyamp

### 🖥️ Desktop & mobile
- Compact borderless window (270 × 515) that switches to a full sidebar layout when you widen it
- **Side by Side layout** for tablets and unfolded foldable phones: the player on one side, Up Next, lyrics or the equalizer on the other
- Drag by the top edge, **right-click the top edge** for minimize / maximize / always-on-top / close
- **Pull-down arrow** (or drag the player down) to go back
- Mini player that stays on top
- **Show on all desktops** when you switch virtual desktops
- **Keep the screen on** while music is playing
- OS media keys and now-playing controls
- **Android**: background playback with notification and lock-screen controls, Bluetooth and headset buttons
- **Android back button and back swipe** step back one level at a time: a submenu, a menu, the player, the previous page. On Home the app goes to the background and the music keeps playing
- On phones and touch screens, menus slide up from the bottom and can be **dragged down to close**

### 🔐 Sign-in
A short **welcome setup** walks you through signing in, picking your music library and choosing your look and sound. Username & password or **Quick Connect**. Playback is reported to Jellyfin, so play counts and history stay in sync.

## Download & install

Get the latest version from **[Releases](https://github.com/g-nit/jellyamp/releases/latest)**.

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | `Jellyamp_x.y.z_x64-setup.exe` | ARM64 build also available |
| macOS 10.15+ | `Jellyamp_x.y.z_universal.dmg` | Intel and Apple Silicon |
| Debian / Ubuntu | `Jellyamp_x.y.z_amd64.deb` | Also `arm64`. Raspberry Pi 32-bit: use Docker |
| Fedora / openSUSE | `Jellyamp-x.y.z-1.x86_64.rpm` | |
| Any Linux | `Jellyamp_x.y.z_amd64.AppImage` | |
| Android 7.0+ | `Jellyamp_x.y.z_android_universal.apk` | Universal: every phone CPU (ARM 64-bit, ARM 32-bit, x86) in one file |
| Docker | `ghcr.io/g-nit/jellyamp` | Web player for every Linux architecture |

### Windows
Run the setup file. The installer isn't code-signed yet, so Windows SmartScreen may say it "protected your PC". Click **More info → Run anyway**.

### macOS
Open the `.dmg` and drag Jellyamp to Applications. The app isn't signed with an Apple Developer ID yet, so the first time, **right-click Jellyamp → Open** (or allow it in System Settings → Privacy & Security).

### Linux
```bash
sudo apt install ./Jellyamp_x.y.z_amd64.deb      # Debian / Ubuntu
sudo dnf install ./Jellyamp-x.y.z-1.x86_64.rpm  # Fedora
chmod +x Jellyamp_*.AppImage && ./Jellyamp_*.AppImage
```
The packages pull in the GStreamer plugins WebKitGTK needs for FLAC/AAC/Opus. If a format won't play, install `gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav`.

### Android
Download the `.apk` on your phone and open it. Allow installs from your browser if Android asks. The first time you play music, allow notifications so the playback controls appear on the lock screen.

### Docker
A self-hosted web player you can open from any browser on your network. Images are published for `amd64`, `arm64`, `arm/v7`, `arm/v6`, `386`, `ppc64le`, `s390x` and `riscv64`, so it runs on PCs, NAS boxes and Raspberry Pis.

#### Option 1: Docker Compose (recommended)

1. Create a folder, for example `jellyamp`, and inside it a file named `docker-compose.yml` with this content:

```yaml
services:
  jellyamp:
    image: ghcr.io/g-nit/jellyamp:latest
    container_name: jellyamp
    ports:
      - "8097:80"          # open http://<your-server>:8097 (change 8097 if it's taken)
    environment:
      # Optional: pre-fill your Jellyfin address on the sign-in screen
      - JELLYAMP_SERVER=http://192.168.1.10:8096
      # Optional: set to true to hide the "Change server" option
      - JELLYAMP_LOCK_SERVER=false
    restart: unless-stopped
```

2. Change `JELLYAMP_SERVER` to your Jellyfin address (or delete that line).
3. Start it from that folder:

```bash
docker compose up -d
```

4. Open `http://<your-server-ip>:8097` and sign in with your Jellyfin account.

To update later:

```bash
docker compose pull && docker compose up -d
```

#### Option 2: One command

```bash
docker run -d --name jellyamp -p 8097:80 \
  -e JELLYAMP_SERVER=http://192.168.1.10:8096 \
  --restart unless-stopped ghcr.io/g-nit/jellyamp:latest
```

#### Synology (Container Manager)

1. Open **Container Manager → Project → Create**.
2. Name it `jellyamp`, pick a folder (e.g. `/docker/jellyamp`), choose **Create docker-compose.yml**, and paste the Compose file above.
3. Click **Next → Done**. Then open `http://<your-nas-ip>:8097`.

#### Settings

| Variable | Default | Purpose |
|---|---|---|
| `JELLYAMP_SERVER` | empty | Pre-fills your Jellyfin address on the sign-in screen |
| `JELLYAMP_LOCK_SERVER` | `false` | `true` hides "Change server" |

> If you serve Jellyamp over **https**, your Jellyfin address must be https too: browsers block http audio on https pages.

## Requirements
- **Jellyfin 10.9 or newer**, needed for lyrics and loudness leveling (10.8 mostly works without them).
- For loudness leveling, run the **Audio Normalization** scheduled task on your server once (Dashboard → Scheduled Tasks).
- For lyrics, put `.lrc` files next to your music or install a lyrics plugin on Jellyfin.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Seek 10 s |
| `Shift` + `←` / `→` | Previous / next track |
| `↑` / `↓` | Volume |
| `S` / `R` | Shuffle / repeat |
| `L` / `Q` | Lyrics / queue |
| `/` | Search |
| `Esc` | Close Now Playing |

## Troubleshooting

**A track won't play.** Open **Settings → Test playback** and click **Run test**. It checks your server, the track's format and the stream, and tells you what's wrong (for example a reverse proxy blocking audio, an expired login, or transcoding not working on the server).

**Tracks play silently.** A reverse proxy in front of Jellyfin is probably stripping CORS headers. Allow CORS for the Jellyamp address, or turn on **Settings → Compatibility audio mode** (this turns off EQ and the visualizer).

**Leveling does nothing.** Run the **Audio Normalization** task on your server.

**Windows still shows an old icon after updating.** Unpin Jellyamp, run `ie4uinit.exe -show` from Win + R, and pin it again.

## FAQ

**Is this affiliated with Plex, Plexamp or Jellyfin?**
No. Jellyamp is an independent project. It's inspired by how Plexamp feels and works with any Jellyfin server.

**Does it collect any data?**
No. Jellyamp only talks to your own Jellyfin server.

**Can I use it on my phone?**
Yes. Use the Android app, or open the Docker web player in your phone's browser.

## Support the project
Jellyamp is free and built in my spare time. If it makes your music better, you can **[buy me a coffee ☕](https://buymeacoffee.com/gnit)**.

Bug reports and ideas are welcome in [Issues](https://github.com/g-nit/jellyamp/issues).

## License
Jellyamp is free to download and use. © gnit. All rights reserved.
