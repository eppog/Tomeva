<div align="center">
  <img src="assets/logo.png" alt="Tomeva Logo" width="128" height="128" />
  <h1>Tomeva</h1>
  <p><strong>A calm, free, and private audiobook library, chapter editor, player, and TV caster for Windows—with optional Wi-Fi &amp; USB sync to Tomeva for Android.</strong></p>

  <p>
    <a href="https://github.com/eppog/Tomeva/releases"><img src="https://img.shields.io/badge/release-v1.4.1-c4862b?style=flat-square" alt="Release v1.4.1" /></a>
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
    <a href="#tomeva-for-android">Android</a> ·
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

Most audiobook collections end up scattered across folders of `.m4b`, `.m4a`, `.mp3`, `.opus`, `.flac`, and `.aax` files—with messy chapter names, missing covers, duplicate copies, and no simple way to organise, listen, read along, cast to your TV, or enjoy your books on your phone without uploading everything to the cloud.

**Tomeva** gives your audiobooks a calm, book-inspired home right on your computer:
- **100% Free on Windows** — Every desktop feature is unlocked from day one. No subscriptions, no ads, no accounts.
- **100% Private &amp; Offline** — No cloud servers, no tracking, and no silent background internet traffic. Everything stays on your PC.
- **Your Audio Files Stay Safe** — Tomeva never renames, moves, or changes your original audio files when scanning or editing. Your edits, notes, ratings, bookmarks, collections, covers, and listening progress are saved separately in `%APPDATA%\tomeva\library.json` (and any optional export, merge, or cleanup always creates fresh copies or uses your Windows Recycle Bin).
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

| Convert, Merge &amp; Export (M4B &amp; Opus) | Android Wi-Fi Sync &amp; QR Pairing |
|---|---|
| ![Tomeva Convert, Merge & Export](docs/images/desktop-export-merge.png) | ![Tomeva Android Wi-Fi Sync & QR Pairing](docs/images/desktop-devices-sync.png) |

---

## Download for Windows

Download **Tomeva v1.4.1** for Windows 10 and 11 (64-bit) from the [**GitHub Releases**](https://github.com/eppog/Tomeva/releases) page:

| Download | Best For |
|---|---|
| **`Tomeva-Setup-1.4.1.exe`** | **Standard Windows installer** — Start Menu &amp; Desktop shortcuts, clean uninstaller, and the offline subtitle engine built in. |
| **`Tomeva-Portable-1.4.1.exe`** | **Portable build** — run straight from any folder or USB drive with no installation (downloads the offline subtitle engine only if you use it). |

> **Windows SmartScreen note:** Tomeva is independent freeware without a paid code-signing certificate. If Windows shows *"Windows protected your PC"* the first time you open it, click **More info → Run anyway** (checksums are published on every release page so you can verify your download).

---

## Features

### Warm, Book-Inspired Library &amp; Smart Scanning
- **Watch Multiple Folders Easily:** Add audiobook folders from as many drives as you want. If you later add a parent folder, Tomeva automatically merges any subfolders you already added so nothing is scanned twice.
- **One Clean Entry Per Book:** Automatically combines multi-file MP3/M4A/FLAC folders, multi-disc sets (`CD1/`, `Disc 2/`), and multi-part `.m4b` files into a single audiobook with ordered chapters.
- **Automatic Cleanup for Archive.org &amp; LibriVox Downloads:** When a downloaded folder contains several audio qualities of the same book (like M4B plus extra MP3 copies), Tomeva automatically picks the best version, reads the included info file, ignores audio-graph images when choosing covers, and offers a safe one-click button to send the unused extra files to your Recycle Bin.
- **Woven Cloth Covers, Badges &amp; Collections:** Books without cover art automatically get a classic woven book-cloth cover. Tag where each copy came from with **8 Physical Source Media charms** (`Audio CD`, `MP3 CD`, `Cassette Tape`, `Vinyl LP`, `Reel-to-Reel`, `Playaway`, `Radio / Broadcast`, or `Digital Release`), pin its **Origin Catalog** (`Audible`, `LibriVox`, `Archive.org`, etc.), mark **Favorites** and **Finished** books, and organise with 16 collection colours.
- **Protected File Detection:** Reads embedded chapters and book info across all common formats, and clearly flags locked Audible (`.aax`, `.aaxc`, `.aa`) and Apple FairPlay files.
- **Comfortable Workspace:** Switch between cosy Dark and warm parchment Light modes, collapse panels you aren't using, and drag any popup window anywhere on screen (double-click its title bar to recenter).

### Built-In Audio Studio &amp; Audiobook Player
- **10-Band Equalizer &amp; Voice Controls:** Make voices clearer and easier to listen to with a 10-band equalizer, automatic **Voice Leveler**, harsh-"S" softening (**De-Esser**), **Volume Boost (up to +15 dB)** for quiet recordings, **Skip Silence**, **Noise Reduction**, **Pitch** adjustment, **L/R Balance**, **Mono**, 7 ready-made audiobook presets, and your own saved **Sound Profiles**.
- **Made for Long Listening:** Full-width **Book / Chapter** progress bar with **6-colour Bookmark pins**, **A–B Repeat** looping (even across multi-file chapters), per-book playback speed (`0.75×–2.5×`), Sleep Timer (minutes or End of Chapter), Smart Auto-Rewind after pauses, Skip Intro/Outro, and Auto-Play Next Book.

### Book Info Editor, 15 Online Sources &amp; Soundwave Chapter Builder
- **Easy Book &amp; Chapter Editing (`⋯`):**
  - **One-Click Text Cleanup:** Fix capitalisation, underscores, and `(Unabridged)` clutter with `Title Case`, `Sentence Case`, or `Cleanup Only`.
  - **15 Online Book Sources:** Search Audible (US/UK/CA/AU) with 10-region chapter lookup, **LibriVox** (including real readers, full chapter lists &amp; covers), **Archive.org**, Apple Books, Apple iTunes, Storytel, Goodreads, Google Books, Open Library, MusicBrainz, FantLab, and Wikipedia at once—with smart relevance ranking, Origin Catalog preferences, and batch auto-fill for missing details.
  - **Visual Soundwave &amp; Chapter Tools:** Zoom into the audio waveform (or collapse it out of the way), drop start/end markers with a right-click, pull chapters from your eBook, text/CUE files, or silence detection, and batch-rename messy chapters in one click with **Template Mode** (e.g. turn `01 - I. The Beginning` into `Chapter 1: The Beginning`) with a live preview.
- **Convert, Merge &amp; Export (Upgraded in v1.4.1):** Permanently save your edited details, cover art, and chapters into a clean copy of your files—or reliably merge multi-file audiobooks (including `.m4a` tracks and folders with mixed audio quality or sample rates) into a single chapterized **`.m4b`** OR a single chapterized **`.opus`** audiobook. Always non-destructive—your original files stay untouched.

### Read-Along eBooks, Automatic Offline Subtitles &amp; 6-Language TV Casting
- **Full-Screen Read-Along (`.epub`, `.djvu`, `.txt`):** Read along in a 1-page or 2-page book spread with 6 fonts, Dark/Sepia/Light paper themes, built-in player controls, and text highlighting saved straight to your book notes—no extra eBook software needed.
- **Automatic Offline Subtitles (`.srt`):** Generate synced `.srt` captions from your eBook right on your PC with zero cloud uploads, load multiple `.srt` chapter files at once, and customise caption font, size, and colours straight from the player bar.
- **Cast for TV in All 6 Languages (v1.4.1):** Stream your audiobooks, cover art, chapters, upcoming chapter preview, and live captions directly to Chromecast and Google TV over home Wi-Fi—now fully localised in English, Português, Español, Français, Deutsch, and Italiano.

### Smarter Duplicate Finder
- Spots duplicate editions even when file names or formats don't match—plus an optional **Deep Audio Scan** that compares the actual audio.
- Choose **Keep Best Audio**, **Merge Tracks** (for split parts), **Not a Duplicate** to hide false matches, **Uncombine** to undo anytime, or send redundant copies safely to the Recycle Bin.

### Seamless Home Wi-Fi &amp; USB Sync, Audiobookshelf, Stats &amp; Backups
- **Upgraded 2-Way Sync with Tomeva for Android (v1.4.1):**
  - **QR Code Pairing:** Scan the QR code shown right in Device Manager (or enter the 6-digit PIN) to pair in seconds—and Tomeva reconnects automatically even when your home Wi-Fi IP changes.
  - **Live Phone Inventory:** See your phone's free storage right in Windows, spot which books are already **On Phone**, and filter with **Select Missing** before sending books over.
  - **Continue from PC &amp; Faster Transfers:** Pick up what you're listening to on Windows right on your phone with instant Wi-Fi streaming (and automatic remote PC pause), plus background Opus preparation for faster multi-book transfers.
  - **Full 2-Way Alignment:** Sync progress, bookmarks, ratings, notes, collections, covers, Physical Source Media charms, and Origin Catalog tags—and choose exactly which books sync with per-book **Allow Sync** switches, or transfer over USB / mounted folders.
- **Self-Hosted Audiobookshelf:** Connect to your own Audiobookshelf server to browse, stream, save offline copies, and sync progress.
- **Stats, Backups &amp; Updates:** View your 7-day listening chart and 30-day calendar heatmap, switch between 6 built-in languages (`EN`, `PT`, `ES`, `FR`, `DE`, `IT`), back up your library and saved waveforms when moving to a new PC, and check for new versions anytime under **Settings → About → Check for Updates**.

---

## Tomeva for Android

**Tomeva for Android** is a completely independent audiobook library and player for Android 8.0+—it works 100% on its own with local audiobook folders on your phone (no PC required), and optionally pairs over home Wi-Fi or USB whenever you also use Tomeva for Windows.

- **Warm Literary Mobile Experience (v1.4.1):** Editorial book typography, classic woven cloth covers when artwork is missing, Series grouping &amp; drill-down, Book Detail sheet (check synopses and chapters without stopping playback), swipe gestures, thumb-zone controls, **Undo Accidental Scrub**, fine `0.05×` speed slider (`0.50×–3.00×`) with remaining-time preview, live Sleep Timer countdown, inline bookmark editing, cover-mosaic Collections, 8 Physical Source Media charms, and per-book Wi-Fi Sync switches.
- **Effortless Wi-Fi Sync &amp; Storage Care (v1.4.1):** Zero-permission QR Code pairing, automatic reconnection if your PC's IP changes, resumable transfers (auto-resumes dropped downloads for up to 24 hours) with live speed &amp; ETA, **Continue from PC** instant streaming, **Pack for Trip** quick-queue (*Next 3 Unfinished*, *Fit in 500 MB* with live Opus space savings in Pro), and **Smart Finished-Book Offload** to free phone space while keeping covers, Finished badges, bookmarks, and notes.
- **Generous Free Tier + Optional One-Time Tomeva Pro Unlock (Never a Subscription):** Enjoy local library playback, chapters, bookmarks, up to 3 collections, Android Auto, manual Wi-Fi/USB sync, QR pairing, Continue from PC streaming, Smart Offload, themes, and 6 languages for free—or unlock **Tomeva Pro** once for 15-catalog Online Metadata &amp; Cover Lookup (with 2-column Covers gallery), **Pack for Trip** quick-queue &amp; Opus Wi-Fi Compression, On-Device Opus Converter, Automatic Background Wi-Fi Sync, Google Cast for TV, Auto / Drive Mode, 5-Band Voice Equalizer &amp; Volume Boost, Skip Silence, Character/Location/General Notes, Listening Stats, Audiobookshelf, Flip-to-Pause, Shake-to-Extend Sleep, Skip Intro/Outro, and Unlimited Collections.

| Library &amp; Book Detail | Center Stage Player | 15-Catalog Lookup (Pro) |
|:---:|:---:|:---:|
| <img src="docs/images/android-library-detail.png" alt="Tomeva for Android Library and Book Detail" width="240" /> | <img src="docs/images/android-now-playing.png" alt="Tomeva for Android Now Playing" width="240" /> | <img src="docs/images/android-online-lookup.png" alt="Tomeva for Android 15-Catalog Online Lookup" width="240" /> |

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

- [**Tomeva for Android (Preparing for Google Play)**](https://eppog.github.io/Tomeva/#sync) — Independent Android audiobook player (with optional Windows sync) &amp; Closed Testing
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
