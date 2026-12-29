# Tunebridge releases

**Bridging all your music.** Tunebridge is an Android music player that puts the songs on your phone, your own music
servers, cloud folders and streaming services in one library, one queue and one set of playlists.

This repository holds only the finished apps. Each release is one build and has three APKs:

| File | Edition |
|---|---|
| `Tunebridge-1.….apk` | **Tunebridge** (1.x), the standard edition. Pick this one. |
| `Tunebridge-2.….apk` | **Tunebridge 2**, the Friends and Family edition. Its extras go against some services' rules. |
| `Tunebridge-3.….apk` | **Tunebridge 3**, the owner's personal edition with experimental extras. Not for general use. |

## What it does

**Every edition**
- Plays your phone's music, your own servers (Subsonic / Navidrome, Jellyfin, Emby, Plex, Funkwhale), Google Drive, OneDrive,
  YouTube Music, Spotify, Audius, Mixcloud, radio and podcasts from one queue.
- **Identify a song** playing around you, or in a voice note or video: your own songs without internet, any other with a token of your own from AudD, an online service. When nothing is found, it says what may be wrong.
- A Spotify song that isn't offered in your country is replaced by another version, from Spotify or another service.
- When a YouTube video can't play in other apps, Tunebridge looks for another upload of the same song.
- 10-band equalizer, crossfade, headphone correction, sleep timer, synced lyrics and a visualizer.
- Wake-up alarms with your own music. If the music doesn't start, the phone rings by itself.
- Six looks, and thirteen colours for the logo, app icon, buttons and sliders, from Sunset to Night blue, Rose gold and Bronze.
- A Library with your playlists in groups, each with a play button, and Settings in short sections with a search box.
- Smart playlists, shared playlists, Just for you mixes, listening stats with a yearly recap, and scrobbling.
- Offline downloads (never Spotify, YouTube or TIDAL), duplicate finder, tag fixing, and backups to a file or Google Drive.
- Widgets, Android Auto and Chromecast.
- If Android stops the music because the phone ran short of memory, a notification lets you carry on with one tap.
- Deleting a playlist asks whether its songs should go too. Liked songs, songs in another playlist and your own files stay.
- Deleted songs can be added back while their file is still in Google Drive, OneDrive or on your server.
- It can be your phone's music app: tap a music file in another app and it plays straight away.
- Playlist folders, sorting and searching inside playlists, and a search that forgives typing mistakes and finds songs by their lyrics.
- Smart playlists with up to 20 new songs a day that you don't have yet, played from your streaming services (a switch on each list; off at first in 1.x and Tunebridge 2).
- Songs you play, and the next few, stay on the phone, so the music plays on without internet (not Spotify, YouTube or TIDAL; a switch in Settings, off at first in 1.x and Tunebridge 2).
- An advanced equalizer, and mixes by how songs sound (calm, energetic, upbeat, dark).
- DJ-style transitions on the beat, between songs Tunebridge plays itself.
- Your older listening history from Spotify, ListenBrainz or Last.fm in your stats.
- Pitch per song, looping part of a song, bookmarks, and earlier queues to go back to.
- Ringtones from any part of a song, with a suggestion for the best part.
- New releases on Home with really new music, mostly by artists you don't have yet, and On this day.
- Links and picture cards to share a song, a quick settings tile and app icon shortcuts.
- The whole song's shape on the progress bar.
- Search commands that look through your whole library, and CSV playlist import.
- Only real genres: words like "hits" or "party" don't show as a genre.
- Lost covers of Google Drive and OneDrive songs are fetched again by themselves.
- A short list of what Tunebridge can do, in Settings › Help and about.
- On phones without Google services, the settings explain how microG can help with Google Drive and YouTube playlists.

**Also in Tunebridge 2 and 3**
- **Search by genre:** type "rock" or "hip hop" for a random mix of songs, other ones every time you ask.
- **Music links open here:** tap a music link someone sends you and it opens in Tunebridge. Switch it on once in Settings › Car and shortcuts › Open music links.
- **Listen together:** you and your friends hear the same songs at the same moment.
- The music waits for calls and other apps, and carries on by itself once it's quiet.
- Podcast downloads, chapters, descriptions, skip buttons and a speed for each show.
- TuneIn radio stations by category.
- A Home you arrange yourself, with your music in one block.
- Pinned favourites on Home, and Continue listening from the exact second.
- The settings for own servers, OneDrive and Android Auto are hidden.

**Only in Tunebridge 3**
- A new look and Now Playing, with a waveform for every source.
- Crossfade between more sources, and transitions on the beat with Spotify and YouTube, with a view of what Tunebridge has learned for them so far.
- A driving screen with very large buttons and voice search, which can open by itself when your car connects.
- Free music: whole concerts, albums and songs from the Internet Archive and other open servers, without an account.
- Audiobooks: your own files and LibriVox's free books, with your place, chapters and speed, kept apart from your music.
- Your own videos, with subtitles, swipes for volume and brightness and a floating window. Music videos can go in your playlists.
- Play by voice from Search, a widget or an icon on your home screen.
- Lyrics translated under each line, on your phone, into any of 59 languages.
- Afrikaans as a genre for your own songs.
- Signing in to YouTube playlists and Google Drive through a microG beside Google's own services.
- Your own cover for a Google Drive or OneDrive song.
- Downloads you can pause, schedule, cancel and retry, also a whole concert at once.
- Picking many songs to download at once, and song comments.

## Install

1. Open the newest release below (**Releases** on the right) on your Android phone (Android 8 or newer).
2. Tap the file that starts with `Tunebridge-1` to download it, then open it.
3. Android asks to allow installing apps from your browser: allow it once, then tap **Install**.
4. Open **Tunebridge**. A short setup assistant helps with music access, background playback and the rest; every step can be skipped.

If Tunebridge asks you to update **Android System WebView**, do that in the Play Store (without Google: through your phone's
system updates or app store) and open Tunebridge again. It's the part of
Android that shows Tunebridge's screens, and a very old one can't protect your sign-ins.

## Install with Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) is a free app that installs apps straight from pages like this one and tells you about
new versions. You don't need it: Tunebridge also updates itself (see Updates).

Every release here holds all three editions, so Obtainium has to know which one is yours. With Obtainium installed, tap **one** of these on
your phone. The settings are filled in already:

- **[Add Tunebridge 1.x](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22io.github.thegomtor.unifiedplayer%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FTheGomTor%2FTunebridge-releases%22%2C%22author%22%3A%22TheGomTor%22%2C%22name%22%3A%22Tunebridge%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22Tunebridge-1%5B.%5D%5C%22%2C%5C%22releaseTitleAsVersion%5C%22%3Atrue%2C%5C%22versionSource%5C%22%3A%5C%22releaseTitle%5C%22%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%221%5B.%5D%5B0-9%5D%2B%5B.%5D%5B0-9%5D%2B%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%5C%22%7D%22%7D)**: the standard edition. Pick this one.
- **[Add Tunebridge 2](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22io.github.thegomtor.unifiedplayer%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FTheGomTor%2FTunebridge-releases%22%2C%22author%22%3A%22TheGomTor%22%2C%22name%22%3A%22Tunebridge%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22Tunebridge-2%5B.%5D%5C%22%2C%5C%22releaseTitleAsVersion%5C%22%3Atrue%2C%5C%22versionSource%5C%22%3A%5C%22releaseTitle%5C%22%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%222%5B.%5D%5B0-9%5D%2B%5B.%5D%5B0-9%5D%2B%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%5C%22%7D%22%7D)**: only for friends and family. Its extras go against some services' rules.
- **[Add Tunebridge 3](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22io.github.thegomtor.unifiedplayer%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FTheGomTor%2FTunebridge-releases%22%2C%22author%22%3A%22TheGomTor%22%2C%22name%22%3A%22Tunebridge%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22Tunebridge-3%5B.%5D%5C%22%2C%5C%22releaseTitleAsVersion%5C%22%3Atrue%2C%5C%22versionSource%5C%22%3A%5C%22releaseTitle%5C%22%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%223%5B.%5D%5B0-9%5D%2B%5B.%5D%5B0-9%5D%2B%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%5C%22%7D%22%7D)**: the owner's personal edition with experimental extras. Not for general use.

If the link doesn't open Obtainium, add it by hand:

1. In Obtainium, tap **Add app** and paste `https://github.com/TheGomTor/Tunebridge-releases`.
2. Set **Version source** to **Version from release title** (in older versions, switch on **Use release title as version**).
3. Fill in these two fields for your edition:

| Edition | Filter links by regex | Version regex |
|---|---|---|
| Tunebridge 1.x | `Tunebridge-1[.]` | `1[.][0-9]+[.][0-9]+` |
| Tunebridge 2 | `Tunebridge-2[.]` | `2[.][0-9]+[.][0-9]+` |
| Tunebridge 3 | `Tunebridge-3[.]` | `3[.][0-9]+[.][0-9]+` |

4. Leave the rest as it is, tap **Add**, then **Install**.

- Without the filter, Obtainium may pick another edition. Moving up can't be undone without uninstalling (see Switching editions).
- Obtainium offers every build. Tunebridge itself only tells you about builds that changed something for your edition.
- Already have Tunebridge from this page? Obtainium can take over its updates, and your music, playlists and settings stay.

## Without Google

Tunebridge itself doesn't need the Play Store or a Google account.

**Works without Google services**
- Music on your phone.
- Your own servers: Subsonic / Navidrome, Jellyfin, Emby, Plex and Funkwhale.
- OneDrive, Audius and Mixcloud.
- Radio and podcasts.

**Needs something extra**
- Google Drive and YouTube playlists: microG and an invitation (see below).
- YouTube search: a free key, made with a Google account in any browser.
- Spotify: Spotify Premium and a free Client ID from Spotify, but nothing from Google.

**Doesn't work:** Chromecast, which needs Google's own services.

**Google Drive and YouTube playlists** use Google's sign-in, which only works for people the owner has invited: Google allows 100 at most
while Tunebridge isn't verified there. If you're invited and your phone has no Google services, install **microG Services** from
[microG's own page](https://github.com/microg/GmsCore/wiki), add your Google account in it, and open Tunebridge again.

**Not tried yet:** microG implements the sign-in Tunebridge uses, but nobody has tested it on a phone without Google. These lists come from how
Tunebridge is built, not from a test on such a phone either.

## Updates

Tunebridge looks here each time it starts and tells you when a new version of **your edition** is out, but only when that
build changed something for it. Tap **Update**, allow **Install unknown apps** for Tunebridge the first time, then
**Update** in Android's installer. Your music, playlists and settings stay. You can also check by hand in Settings ›
Help and about › About Tunebridge › **Check for updates**.

If your phone ever puts an older version back over a newer one, Tunebridge says so the next time it starts and offers the newest
version straight away (from build 517).

### One-time step for Tunebridge 2 and 3 (from build 406)

If you have **Tunebridge 2 2.2.48 or older**, or **Tunebridge 3 3.0.52 or older**, the in-app update stops with
"Couldn't update: The download isn't the version that was offered". Install the newer version by hand once:

1. Open the newest release below on your phone.
2. Tap the file that starts with `Tunebridge-2` (Tunebridge 2) or `Tunebridge-3` (Tunebridge 3) to download it, then open it.
3. Tap **Update** in Android's installer. Your music, playlists and settings stay.

After that, updates work in the app again as usual. Tunebridge 1.x isn't affected.

## Privacy and security

- No account of ours and no server in between: your library stays on your phone.
- Sign-ins, keys and passwords are encrypted on the phone and never go in backups or the error log.
- The main services you sign in to, and app updates, only use encrypted connections. Tunebridge asks before it sends a sign-in for your
  own server over the internet unencrypted.
- The microphone is only used when you tap a button for it, and recordings aren't kept. A snippet goes to AudD only if you've saved a token and
  it isn't one of your own songs. In Tunebridge 3, play by voice uses the phone's own speech recognition (usually Google's). The waveform and DJ transitions for streaming songs need the same permission, but they only read how loud the
  phone's own sound is and record nothing.
- Songs you cast go through your phone, so the Chromecast never gets your server sign-in.
- An update only installs if it's signed with the same key as the version you have.

## Switching editions

Editions only go up: **1.x → Tunebridge 2 → Tunebridge 3**. Installing a higher edition over a lower one keeps your music,
playlists and settings. Going back down isn't possible by installing over it (Android says "App not installed"):
uninstall the higher edition first, then install the one you want, and restore your backup (Settings › Backup and storage ›
Backup, or Google Drive) to get your playlists and likes back.

## What's new

Each release lists its changes grouped by edition (All editions, Tunebridge 1.x, Tunebridge 2, Tunebridge 3). The app's
**What's new** shows only your edition's changes since the version you have.

## Questions or problems

Settings › Help and about › **Error log** › Share sends a log with no keys, passwords or e-mail addresses in it.
