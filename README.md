# Tunebridge releases

**Bridging all your music.** Tunebridge is an Android music player that puts the songs on your phone, your own music
servers, cloud folders and streaming services in one library, one queue and one set of playlists.

This repository holds only the finished apps. Each release is one build and has three APKs:

| File | Edition |
|---|---|
| `Tunebridge-1.5.NN.apk` | **Tunebridge** (1.x), the standard edition. Pick this one. |
| `Tunebridge-2.2.NN.apk` | **Tunebridge 2**, the Friends and Family edition. Its extras go against some services' rules. |
| `Tunebridge-3.0.NN.apk` | **Tunebridge 3**, the owner's personal edition with experimental extras. Not for general use. |

## What it does

**Every edition**
- Plays your phone's music, your own servers (Subsonic / Navidrome, Jellyfin, Emby, Plex, Funkwhale), Google Drive, OneDrive,
  YouTube Music, Spotify, Audius, Mixcloud, radio and podcasts from one queue.
- 10-band equalizer, crossfade, headphone correction, sleep timer, wake-up alarms, synced lyrics and a visualizer.
- Smart playlists, shared playlists, Just for you mixes, listening stats with a yearly recap, and scrobbling.
- Offline downloads (never Spotify, YouTube or TIDAL), duplicate finder, tag fixing, and backups to a file or Google Drive.
- Widgets, Android Auto and Chromecast.

**Also in Tunebridge 2 and 3**
- **Music links open here:** tap a music link someone sends you and it opens in Tunebridge. Switch it on once in Settings › Open music links.
- **Listen together:** you and your friends hear the same songs at the same moment.
- Podcast downloads, chapters, descriptions, skip buttons and a speed for each show.
- TuneIn radio stations by category.
- Pinned favourites on Home, and Continue listening from the exact second.
- The settings for own servers, OneDrive and Android Auto are hidden.

**Only in Tunebridge 3**
- A new look and Now Playing, with a waveform for every source and the whole song's shape on the progress bar.
- Pitch per song, looping part of a song, bookmarks, and earlier queues to go back to.
- New releases and On this day on Home, share cards, song comments, a quick settings tile and app icon shortcuts.
- Batch downloads, search commands and CSV playlist import.

## Install

1. Open the newest release below (**Releases** on the right) on your Android phone (Android 8 or newer).
2. Tap the `Tunebridge-1.5.NN.apk` file to download it, then open it.
3. Android asks to allow installing apps from your browser: allow it once, then tap **Install**.
4. Open **Tunebridge**. A short setup assistant helps with music access, background playback and the rest; every step can be skipped.

## Updates

Tunebridge looks here each time it starts and tells you when a new version of **your edition** is out, but only when that
build changed something for it. Tap **Update**, allow **Install unknown apps** for Tunebridge the first time, then
**Update** in Android's installer. Your music, playlists and settings stay. You can also check by hand in Settings ›
Backup & help › About Tunebridge › **Check for updates**.

### One-time step for Tunebridge 2 and 3 (from build 406)

If you have **Tunebridge 2 2.2.48 or older**, or **Tunebridge 3 3.0.52 or older**, the in-app update stops with
"Couldn't update: The download isn't the version that was offered". Install the newer version by hand once:

1. Open the newest release below on your phone.
2. Tap `Tunebridge-2.2.NN.apk` (Tunebridge 2) or `Tunebridge-3.0.NN.apk` (Tunebridge 3) to download it, then open it.
3. Tap **Update** in Android's installer. Your music, playlists and settings stay.

After that, updates work in the app again as usual. Tunebridge 1.x isn't affected.

## Switching editions

Editions only go up: **1.x → Tunebridge 2 → Tunebridge 3**. Installing a higher edition over a lower one keeps your music,
playlists and settings. Going back down isn't possible by installing over it (Android says "App not installed"):
uninstall the higher edition first, then install the one you want, and restore your backup (Settings › Backup & help ›
Backup, or Google Drive) to get your playlists and likes back.

## What's new

Each release lists its changes grouped by edition (All editions, Tunebridge 1.x, Tunebridge 2, Tunebridge 3). The app's
**What's new** shows only your edition's changes since the version you have.

## Questions or problems

Settings › Backup & help › Advanced › **Error log** › Share sends a log with no keys, passwords or e-mail addresses in it.
