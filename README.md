<h1 align="center">YMusic TV</h1>
<p align="center"><b>An Android TV edition of the YMusic music player, rebuilt for the remote</b></p>

YMusic TV is my Android TV build of [YMusicV4](https://github.com/ymusic-io/YMusicV4), an open-source music player licensed under GPL-3.0. I designed and built a complete TV interface on top of the upstream player engine: a two-pane layout for the big screen, remote-friendly controls, a local library with backup, internet radio and a floating mini player that works over other apps.

---

## Screenshots

| Home | Video playing | Library |
|:---:|:---:|:---:|
| <img src="images/home.png" width="320" alt="Home" /> | <img src="images/video_playing.png" width="320" alt="Video playing in the now-playing card" /> | <img src="images/library.png" width="320" alt="Library" /> |

| Full-screen video | Full-screen audio | Trending |
|:---:|:---:|:---:|
| <img src="images/fullscreen_video.png" width="320" alt="Full-screen video" /> | <img src="images/now_playing.png" width="320" alt="Full-screen audio" /> | <img src="images/trending.png" width="320" alt="Trending" /> |

| Search | Mini player over Lite Home |
|:---:|:---:|
| <img src="images/search.png" width="320" alt="Search" /> | <img src="images/mini_player.png" width="320" alt="Floating mini player over another app" /> |

---

## What I built for TV

- **Two-pane layout:** browse on the left, with an always-visible now-playing card on the right. The tabs are Home, Trending, For you, Radio, Search, Library and Settings.
- **Now playing:** switch between audio and video, go full screen with HD artwork, pick video quality, and use a remote-friendly equalizer. Hold left or right to seek faster.
- **Song actions:** hold OK on any song to play it, queue it next, favourite it or add it to a playlist.
- **TV library:** favourites and playlists stored on the TV, with rename and delete, plus an optional copy to a YouTube account playlist.
- **Backup and restore:** the whole library saved to a JSON file and merged back in after a reinstall, without deleting anything.
- **Internet radio:** a local station list, favourite stations, search across two radio directories, a LIVE badge and the current song title.
- **Floating mini player:** a channel button opens a mini player over any app, and another plays or pauses from anywhere.
- **TV-specific behaviour:** the screen stays awake during playback, sign-in uses an on-screen web flow, and search keeps its history.
- **Leaner on TV:** phone-only features such as downloads, widgets, picture-in-picture and local files are removed from the TV build.

---

## Architecture

- **Upstream engine:** YMusicV4's Kotlin Multiplatform core handles streaming and playback. I kept my changes to upstream files minimal, behind a single build switch, so new upstream releases merge cleanly.
- **TV interface:** a separate set of Compose Multiplatform screens and state stores for TV, kept in their own package.
- **TV app module:** its own manifest, launcher banner and services for the mini player, remote buttons and wake lock.
- **Local storage:** an on-device database for the TV library, with JSON backup through MediaStore.

| Area | Choice |
|---|---|
| Language | Kotlin (Kotlin Multiplatform) |
| UI | Compose Multiplatform, focus-driven D-pad navigation |
| Platform | Android TV / Google TV |
| System integration | Accessibility service (remote buttons, overlay), foreground playback, wake lock |
| Data | Local SQLite library, JSON backup and restore, Radio Browser and TuneIn directories |

---

## Engineering highlights

**Building on a large open-source codebase.** The TV edition sits on top of an active upstream project. TV code lives in its own modules and packages, and upstream files carry only small build-flag switches, so pulling in new upstream versions is a routine merge rather than a rewrite.

**Designed for the remote.** Every action works with the D-pad, OK and Back. Long-press menus, accelerated seeking and Back jumping straight to the tabs make long lists quick to move through.

**Works across the whole TV.** An accessibility service maps the remote's channel buttons to a floating mini player and play/pause, and shows a title card when the song changes, so music can be controlled while other apps are open.

**Resilient playback.** Transient playback blocks from the streaming source are retried automatically, so a song starts instead of failing.

**Lightweight by requirement.** Phone-only features were removed and artwork is sized for the screen, so the app runs smoothly on a low-memory TV.

---

## Credits and licence

YMusic TV is based on [YMusicV4](https://github.com/ymusic-io/YMusicV4) by the YMusic developers, licensed under the GNU General Public License v3.0. All credit for the original player and its playback engine goes to them. My work is the Android TV interface and the TV integration described above.

---

## About

TV edition designed and built by **Matt**.

[Profile](https://github.com/dracxt)
