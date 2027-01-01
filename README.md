<div align="center">
  <img src="assets/logo.png" alt="Tomeva Logo" width="128" height="128" />
  <h1>Tomeva</h1>
  <p><strong>A calm, free, and private audiobook library, chapter editor, player, and TV caster for Windows—with optional Wi-Fi &amp; USB sync to Tomeva for Android.</strong></p>

  <p>
    <a href="https://github.com/eppog/Tomeva/releases"><img src="https://img.shields.io/badge/release-v1.4.0-c4862b?style=flat-square" alt="Release v1.4.0" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=flat-square" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/languages-6%20built%20in-34d399?style=flat-square" alt="6 Languages" />
    <img src="https://img.shields.io/badge/privacy-100%25%20local-a78bfa?style=flat-square" alt="100% Local" />
    <img src="https://img.shields.io/badge/your%20files-untouched-38bdf8?style=flat-square" alt="Your Files Untouched" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/freeware-All%20Rights%20Reserved-94a3b8?style=flat-square" alt="All Rights Reserved" /></a>
    <a href="https://ko-fi.com/eppog"><img src="https://img.shields.io/badge/support-Ko--fi-ff5e5b?style=flat-square" alt="Support on Ko-fi" /></a>
  </p>

  <p>
    <a href="https://eppog.github.io/Tomeva/">Website &amp; Downloads</a> ·
    <a href="#download-for-windows">Windows</a> ·
    <a href="#features">Features</a> ·
    <a href="#supported-formats">Formats</a> ·
    <a href="#support">Support</a> ·
    <a href="docs/USER_GUIDE.md">User Guide</a> ·
    <a href="docs/FAQ.md">FAQ</a> ·
    <a href="docs/TROUBLESHOOTING.md">Troubleshooting</a> ·
    <a href="docs/PRIVACY_POLICY.md">Privacy Policy</a> ·
    <a href="https://github.com/eppog/Tomeva/issues">Report an Issue</a>
  </p>
</div>

---

## Why Tomeva?

Most audiobook collections end up scattered across folders of `.m4b`, `.mp3`, `.opus`, `.flac`, and `.aax` files—with messy chapter names, missing covers, duplicate copies, and no simple way to organise, listen, read along, cast to your TV, or sync to your phone without uploading everything to the cloud.

**Tomeva** gives your audiobooks a calm, book-inspired home right on your computer:
- **100% Free on Windows** — Every desktop feature is included. No subscriptions, no ads, no accounts.
- **100% Private &amp; Offline** — No cloud servers, no tracking, and no silent background internet traffic. Everything stays on your PC.
- **Your Audio Files Stay Safe** — Tomeva never renames, moves, or changes your original audio files when scanning or editing. Your edits, notes, ratings, bookmarks, collections, covers, and listening progress are saved separately in `%APPDATA%\tomeva\library.json` (and any optional conversion or cleanup always creates new copies or uses your Windows Recycle Bin).
- **Fast Scanning** — Watch folders across any number of drives; rescans skip unchanged files and finish in seconds.

---

## Screenshots

| Dark Mode Library | Light Mode Library |
|---|---|
| ![Tomeva Dark Library](docs/images/desktop-library-dark.png) | ![Tomeva Light Library](docs/images/desktop-library-light.png) |

| Book View &amp; Details Panel | Soundwave &amp; Chapter Editor |
|---|---|
| ![Tomeva Book View](docs/images/desktop-center-stage.png) | ![Tomeva Chapter Editor](docs/images/desktop-chapter-studio.png) |

| Built-In Audio Studio &amp; Equalizer | Full-Screen 2-Page Read-Along |
|---|---|
| ![Tomeva Audio Studio](docs/images/desktop-audio-studio.png) | ![Tomeva 2-Page Read-Along](docs/images/desktop-read-along.png) |

| Batch Chapter Renaming (Template Mode) | Cast to Chromecast &amp; Google TV |
|---|---|
| ![Tomeva Template Mode](docs/images/desktop-template-mode.png) | ![Tomeva Cast to TV](docs/images/desktop-cast-tv.png) |

---

## Download for Windows

Download the latest Windows build from the [**GitHub Releases**](https://github.com/eppog/Tomeva/releases) page:

| Download | Best For |
|---|---|
| **`Tomeva-Setup-1.4.0.exe`** | **Most users** — standard Windows installer with Start Menu &amp; Desktop shortcuts, clean uninstaller, and the offline subtitle engine built in. |
| **`Tomeva-Portable-1.4.0.exe`** | **No install needed** — run straight from any folder or USB drive (downloads the offline subtitle engine only if you use it). |

> **Windows SmartScreen note:** Tomeva is independent freeware without a paid code-signing certificate. If Windows shows *"Windows protected your PC"* the first time you open it, click **More info → Run anyway** (checksums are published on every release page so you can verify your download).

---

## Features

### Warm, Book-Inspired Library &amp; Smart Scanning
- **Watch Multiple Folders Easily:** Add audiobook folders from as many drives as you want. If you later add a parent folder, Tomeva automatically merges any subfolders you already added so nothing is scanned twice.
- **One Clean Entry Per Book:** Automatically combines multi-file MP3/FLAC folders, multi-disc sets (`CD1/`, `Disc 2/`), and multi-part `.m4b` files into a single audiobook with ordered chapters.
- **Automatic Cleanup for Archive.org &amp; LibriVox Downloads:** When a downloaded folder contains several audio qualities of the same book (like M4B plus extra MP3 copies), Tomeva automatically picks the best version, reads the included info file, ignores audio-graph images when choosing covers, and offers a safe one-click button to send the unused extra files to your Recycle Bin.
- **Covers, Badges &amp; Collections:** Books without cover art get a classic book-style cover automatically. Tag where each copy came from (`CD`, `MP3 CD`, `Cassette`, `Vinyl`, `Reel-to-Reel`, `Playaway`, `Radio`, or `Digital`), pin its catalog source (`Audible`, `LibriVox`, `Archive.org`, etc.), mark **Favorites** and **Finished** books, and organise with 16 collection colours.
- **Protected File Detection:** Reads embedded chapters and book info across all common formats, and clearly flags locked Audible (`.aax`, `.aaxc`, `.aa`) and Apple FairPlay files.
- **Comfortable Workspace:** Switch between cosy Dark and warm parchment Light modes, collapse panels you aren't using, and drag any popup window anywhere on screen (double-click its title bar to recenter).

### Built-In Audio Studio &amp; Audiobook Player
- **10-Band Equalizer &amp; Voice Controls:** Make voices clearer and easier to listen to with a 10-band equalizer, automatic **Voice Leveler**, harsh-"S" softening (**De-Esser**), **Volume Boost (up to +15 dB)** for quiet recordings, **Skip Silence**, **Noise Reduction**, **Pitch** adjustment, **L/R Balance**, **Mono**, 7 ready-made audiobook presets, and your own saved **Sound Profiles**.
- **Made for Long Listening:** Full-width **Book / Chapter** progress bar with **6-colour Bookmark pins**, **A–B Repeat** looping (even across multi-file MP3 chapters), per-book playback speed (`0.75×–2.5×`), Sleep Timer (minutes or End of Chapter), Skip Intro/Outro, and Auto-Play Next Book.

### Book Info Editor, 15 Online Sources &amp; Soundwave Chapter Builder
- **Easy Book &amp; Chapter Editing (`⋯`):**
  - **One-Click Text Cleanup:** Fix capitalisation, underscores, and `(Unabridged)` clutter with `Title Case`, `Sentence Case`, or `Cleanup Only`.
  - **15 Online Book Sources:** Search Audible (US/UK/CA/AU), **LibriVox** (including full chapter lists), **Archive.org**, Apple Books, Apple iTunes, Storytel, Goodreads, Google Books, Open Library, MusicBrainz, FantLab, and Wikipedia at once—or fill missing info across many books in a batch.
  - **Visual Soundwave &amp; Chapter Tools:** Zoom into the audio waveform (or collapse it out of the way), drop start/end markers with a right-click, fetch chapters from your eBook, text/CUE files, or silence detection, and batch-rename messy chapters in one click with **Template Mode** (e.g. turn `01 - I. The Beginning` into `Chapter 1: The Beginning`) with a live preview.
- **Convert, Embed &amp; Export:** Permanently save your edited details, cover art, and chapters into a clean copy of your files, shrink large books into compact `.opus` files (keeping chapters and covers), or merge a folder of MP3 tracks into a single chaptered `.m4b` audiobook.

### Read-Along eBooks, Automatic Offline Subtitles &amp; TV Casting
- **Full-Screen Read-Along (`.epub`, `.djvu`, `.txt`):** Read along in a 1-page or 2-page book spread with 6 fonts, Dark/Sepia/Light paper themes, built-in player controls, and text highlighting saved straight to your book notes—no extra eBook software needed.
- **Automatic Offline Subtitles (`.srt`):** Generate synced `.srt` captions from your eBook right on your PC with zero cloud uploads, load multiple `.srt` chapter files at once, and customise caption font, size, and colours straight from the player bar.
- **Cast to Chromecast &amp; Google TV:** Stream your audiobooks, cover art, chapters, upcoming chapter preview, and live captions directly to your TV over local Wi-Fi.

### Smarter Duplicate Finder
- Spots duplicate editions even when file names or formats don't match—plus an optional **Deep Audio Scan** that compares the actual audio.
- Choose **Keep Best Audio**, **Merge Tracks** (for split parts), **Not a Duplicate** to hide false matches, **Uncombine** to undo anytime, or send redundant copies safely to the Recycle Bin.

### Optional Android Sync, Audiobookshelf, Stats &amp; Backups
- **Optional 2-Way Sync with Tomeva for Android:** Pair over your home Wi-Fi with automatic discovery and a 6-digit PIN, pick which books sync with **Allow Sync**, send books to your phone in one click, or connect via USB / mounted folders.
- **Self-Hosted Audiobookshelf:** Connect to your own Audiobookshelf server to browse, stream, save offline copies, and sync progress.
- **Stats, Backups &amp; Updates:** View your 7-day listening chart and 30-day calendar heatmap, switch between 6 built-in languages (`EN`, `PT`, `ES`, `FR`, `DE`, `IT`), back up your library and saved waveforms when moving to a new PC, and check for new versions anytime under **Settings → About → Check for Updates**.

---

## Supported Formats

| Type | Extensions | Chapters &amp; Book Info | Plays Directly | Locked File Detection |
|---|---|:---:|:---:|:---:|
| **M4B / M4A / MP4 / AAC** | `.m4b`, `.m4a`, `.mp4`, `.aac` | Embedded chapters, `.cue` &amp; info files | Yes (DRM-free) | Apple FairPlay |
| **MP3** | `.mp3` | Embedded chapters &amp; folder chapters | Yes | OverDrive Watermark |
| **Opus / OGG / WebM / MKA** | `.opus`, `.ogg`, `.oga`, `.webm`, `.mka` | Embedded chapters, covers &amp; info files | Yes | — |
| **FLAC / WAV** | `.flac`, `.wav` | Embedded tags &amp; folder chapters | Yes | — |
| **Audible** | `.aax`, `.aaxc`, `.aa` | Title, author, narrator, cover, chapters | Locked (DRM) | Audible DRM |
| **Read-Along &amp; Captions** | `.epub`, `.djvu`, `.txt`, `.srt` | Chapters, bookmarks &amp; synced captions | Full-screen Reader &amp; CC | — |

---

## Help Translate Tomeva

Tomeva currently includes **6 built-in languages**: English, Português, Español, Français, Deutsch, and Italiano. We're looking for volunteers to help translate Tomeva into more languages!

**No coding needed** — translating simply means going through a single plain text list of short words and phrases at your own pace, and every volunteer is credited inside the app.

- [**Volunteer to Translate Tomeva →**](https://github.com/eppog/Tomeva/issues/new?title=Translation%20Volunteer%20—%20%5BLanguage%5D&body=Language%20I%27d%20like%20to%20translate%20Tomeva%20into%3A%20)

---

## Support

Tomeva for Windows is **100% free** with no ads, accounts, or subscriptions. If Tomeva saves you time organising and enjoying your audiobooks, you can support ongoing development with a one-time tip on Ko-fi:

<p>
  <a href="https://ko-fi.com/eppog"><img src="https://img.shields.io/badge/Support%20Tomeva%20on-Ko--fi-ff5e5b?style=for-the-badge" alt="Support Tomeva on Ko-fi" /></a>
</p>

---

## Documentation &amp; Links

- [**Tomeva for Android (Coming Soon — Google Play)**](https://eppog.github.io/Tomeva/#sync) — Standalone Android audiobook player (with optional Windows sync) &amp; Closed Testing
- [**User Guide &amp; How-Tos**](docs/USER_GUIDE.md) — Step-by-step guide to every feature
- [**Frequently Asked Questions (FAQ)**](docs/FAQ.md) — Privacy, folder tips, DRM, duplicates, Read-Along &amp; moving PCs
- [**Troubleshooting Guide**](docs/TROUBLESHOOTING.md) — Quick fixes for scanning, playback, subtitles, TV casting, Wi-Fi sync &amp; USB
- [**Privacy Policy**](docs/PRIVACY_POLICY.md) — Local-only storage, permissions &amp; optional online features
- [**Open-Source Notices**](THIRD_PARTY_LICENSES.txt) — Third-party software licenses
- [**Changelog**](CHANGELOG.md) — Release history
- [**Report a Bug / Request a Feature**](https://github.com/eppog/Tomeva/issues)

---

## License &amp; Credits

Created by **eppog**. Copyright © 2026 **eppog**. All Rights Reserved. See [LICENSE](LICENSE) for terms of use.
