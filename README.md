<div align="center">
  <img src="assets/logo.png" alt="Tomeva Logo" width="128" height="128" />
  <h1>Tomeva</h1>
  <p><strong>A calm, 100% local &amp; non-destructive desktop audiobook library manager, studio editor, player, Google Cast hub, and optional 2-way Android sync for Windows.</strong></p>

  <p>
    <a href="https://github.com/eppog/Tomeva/releases"><img src="https://img.shields.io/badge/release-v1.4.0-c4862b?style=flat-square" alt="Release v1.4.0" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%20x64-0078d4?style=flat-square" alt="Windows x64" />
    <img src="https://img.shields.io/badge/languages-6%20bundled-34d399?style=flat-square" alt="6 Languages" />
    <img src="https://img.shields.io/badge/privacy-100%25%20local-a78bfa?style=flat-square" alt="100% Local" />
    <img src="https://img.shields.io/badge/files-non--destructive-38bdf8?style=flat-square" alt="Non-Destructive" />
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

Most audiobook listeners end up with folders full of `.m4b`, `.mp3`, `.opus`, `.flac`, and `.aax` files scattered across drives — with inconsistent tags, multi-file chapter folders, redundant multi-quality downloads, and no clean way to organize, edit chapters, read along, listen on desktop, cast to TV, and sync to Android without uploading everything to a cloud server.

**Tomeva** gives your local audiobook collection a calm, editorial **Warm Literary Library** home:
- **100% Free on Windows** — Every desktop feature included. No subscriptions, no ads, no accounts.
- **100% Local &amp; Private** — No cloud servers, no telemetry, no background update pings. Everything stays on your PC.
- **Non-Destructive by Default** — Tomeva never renames, moves, or overwrites your audio files during scanning or editing. All edits, notes, ratings, bookmarks, collections, covers, and playback positions live in `%APPDATA%\tomeva\library.json` (and optional embedding, conversion, or redundant-file cleanup always offers safe Windows Recycle Bin support).
- **Fast Incremental Scanning** — Watches multiple root folders (with automatic nested-folder consolidation) and skips unchanged files in milliseconds.

---

## Screenshots

| Warm Espresso Dark Library | Warm Parchment Light Library |
|---|---|
| ![Tomeva Dark Library](docs/images/desktop-library-dark.png) | ![Tomeva Light Library](docs/images/desktop-library-light.png) |

| Center-Stage View &amp; Right Inspector | Collapsible Soundwave &amp; Chapters Studio |
|---|---|
| ![Tomeva Center Stage](docs/images/desktop-center-stage.png) | ![Tomeva Soundwave Chapter Studio](docs/images/desktop-chapter-studio.png) |

| 10-Band ISO Audio Studio | Full-Screen 2-Page EPUB / DjVu Read-Along |
|---|---|
| ![Tomeva 10-Band Audio Studio](docs/images/desktop-audio-studio.png) | ![Tomeva 2-Page Read-Along](docs/images/desktop-read-along.png) |

---

## Download for Windows

Download the latest Windows build from the [**GitHub Releases**](https://github.com/eppog/Tomeva/releases) page:

| Installer | Best For |
|---|---|
| **`Tomeva-Setup-1.4.0.exe`** | Standard Windows installation wizard with custom install path, Start Menu &amp; Desktop shortcuts, bundled offline Whisper `v1.9.6` runtime, and clean uninstaller. |
| **`Tomeva-Portable-1.4.0.exe`** | Standalone portable `.exe` — run directly from any folder or USB drive with zero installation (downloads Whisper runtime on demand in-app). |

> **Windows SmartScreen note:** Tomeva is an independent freeware app distributed without a paid code-signing certificate. If Windows Defender SmartScreen displays *"Windows protected your PC"* on first launch, click **More info → Run anyway** (SHA-256 checksums are published alongside every release).

---

## Features

### Warm Literary Library &amp; Smart Scanning
- **Multi-Folder Watching with Nested Consolidation:** Watch as many audiobook drives or folders as you want. Adding a parent folder automatically consolidates nested child roots so books are never scanned twice.
- **Automatic Book Grouping &amp; Multi-Quality Deduplication:** Collapses multi-file folders (`01.mp3`, `02.mp3`, …), multi-disc sets (`CD1/`, `Disc 2/`), and multi-part `.m4b` files (including chapter-range splits like `01-16` / `17-31`) into **one clean entry per audiobook**. Automatically prefers the best audio format (e.g., M4B over redundant 64/128 kbps MP3 copies in Archive.org/LibriVox bundles), self-heals stale chapters on rescan, and lets you safely move redundant audio files to the Recycle Bin.
- **Cloth-Bound Placeholder Covers, Format Charms &amp; Physical Media Badges:** Books without artwork get warm deterministic cloth-bound covers across Library Grid/List, Center Stage, Player, and Modals. Tag any audiobook with its **Source Physical Media** charm (`CD`, `MP3 CD`, `Cassette`, `Vinyl`, `Reel`, `Playaway`, `Radio`, `Digital`), **Preferred Audiobook Origin Source** (`Audible`, `LibriVox`, `Archive.org`, `Apple Books`, etc.), 4-family ink format badges (`M4B`, `MP3`, `OPUS`, `FLAC`), **Favorite**, **Finished**, **Listening**, **Sync** badges, and 16 unique collection colors.
- **Binary DRM &amp; Sidecar Inspection:** Extracts Nero `chpl`, QuickTime tracks, ID3v2 `CHAP`, OverDrive MediaMarkers, Ogg/Opus `CHAPTER001` Vorbis chapters, Audiobookshelf `metadata.json`, and offline Archive.org/LibriVox `*_meta.xml` sidecars (filtering out spectrogram images automatically), while clearly flagging Audible `AAX` / `AAXC` / `AA`, Apple FairPlay, and CENC.
- **Polished, Responsive Workspace:** Minimum window bounds prevent overlapping UI, hover-reveal chevrons tidy the left sidebar and right inspector, and every modal window is **globally draggable** (double-click any header to recenter).

### 10-Band Audio Studio &amp; Audiobook Player
- **10-Band ISO Graphic Equalizer (`32 Hz` – `16 kHz`):** Live smooth brass response curve, **Voice Leveler** (dynamic compression), **De-Esser** (`6.8 kHz`), **Volume Boost (`0 to +15 dB`)**, **Skip Silence**, **Noise Reduction**, **Pitch Shift (`-6` to `+6` st)**, **L/R Balance**, **Mono**, **7 built-in audiobook presets**, and saved custom **Sound Profiles** inside a draggable studio window.
- **Precision Player Controls:** Full-width **Book / Chapter** zoom SeekBar with **6-color Bookmark pins**, **A–B Repeat** with green `A`/`B` markers and cross-track MP3 looping, per-book speed (`0.75×–2.5×`), Sleep Timer (minutes or End of Chapter), Skip Intro/Outro, and Auto-Play Next Book.

### Center-Stage Studio, 15-Source Scraper &amp; Convert / Embed / Export
- **Streamlined Metadata &amp; Chapter Studio (`⋯`):**
  - **Quick Text Cleanup:** 1-row `Title Case`, `Sentence Case`, and `Cleanup Only` bar to fix casing, underscores, and `(Unabridged)` / `[tag]` noise cleanly.
  - **15-Source Online Lookup &amp; Preferred Origin Source:** Parallel lookup across **Audible (US/UK/CA/AU) + Audnexus**, **LibriVox** (full chapter lists, readers, covers &amp; summaries), **Archive.org**, **Apple Books**, **Apple iTunes**, **Storytel**, **Goodreads**, **Google Books**, **Open Library**, **MusicBrainz**, **FantLab**, and **Wikipedia** — plus a per-book **`+ Source`** charm (with auto-fetch &amp; 1-click re-fetch), a global default catalog setting, and **Batch Auto-Fill Missing Info**.
  - **Collapsible Soundwave &amp; Fused Chapter Workshop:** Collapsible high-res Soundwave with **`✓ Cached`** / **`Indexing N%`** status pills, compact zoom/playhead controls, high-contrast light-mode playhead, and right-click `START`/`END` range pins; fused **`Get Chapters`** (`From eBook` · `Paste / File` · `Silence Scan` + `Fetch Online ↗`), **`Rename`** (**Template Mode** with starter pills like `Chapter 1: Title`, `Title Only`, `I. Title`, `01. Title`, `Chapter One: Title`, `{n}`/`{0n}`/`{roman}`/`{word}`/`{title}`/`{raw}` tokens, stacked double-numbering cleanup, live preview &amp; collapsible *Find &amp; Replace*), **`Timing`** (`Shift Markers` &amp; `Equal Split`), single **`Export ▾`** (`.txt` / `.cue`), and de-cluttered chapter rows (`▶` + `⋯` menu).
- **Unified `Convert, Embed & Export` Studio:** Losslessly embed metadata, cover art &amp; chapters (`Keep Original`), convert any DRM-free book (`M4B`, `M4A`, `MP3`, `FLAC`, `WAV`, `OGG`) to compact **Opus (`.opus`)** with portable embedded chapters &amp; cover art, or create a single chapterized **M4B (`.m4b`)** (including multi-file merging) with live size estimates and Recycle Bin options.

### EPUB, DjVu &amp; Text Read-Along, Offline Whisper `.srt` &amp; Chromecast TV
- **Full-Screen Read-Along Reader (`.epub`, `.djvu`, `.txt`):** Built-in pure-TypeScript **DjVu v3** decoder (including `NAVM` bookmarks and Archive.org `*_djvu.xml` / `*_djvu.txt`) alongside `.epub` and `.txt`. Features **1-Page / 2-Page Book Spread**, **6-font selector**, Dark/Sepia/Light paper themes, audio-to-text cadence calibration, minified player bar, and inline **word &amp; phrase highlighting** synced with Inspector Notes.
- **Offline Whisper `v1.9.6` eBook → `.srt` Generator &amp; Multi-SRT Import:** Aligns local speech timestamps onto clean `.epub`/`.djvu`/`.txt` text to generate per-chapter or combined `.srt` subtitles, lets you **import multiple `.srt` files at once** from the Inspector, sorts chapter `.srt` files naturally, and provides custom **CC Subtitle Styling** (font, size, text &amp; background color) right from the Player Bar.
- **Google Cast &amp; Tomeva TV Receiver (`v9`):** Cast audiobooks, cover art, chapters, and live `.srt` captions to Chromecast &amp; Google TV with Warm Espresso Dark styling, OLED burn-in protection, **Up Next** chapter preview, and playback speed badge.

### Smart Duplicates &amp; Deep Audio Scan
- Detects duplicate editions via **ASIN/ISBN**, **Title &amp; Author**, **Exact File**, **Chapter Structure Fingerprinting**, **Multi-Part / Split-Disc detection**, **Redundant Multi-Quality Folder Files**, and an on-demand **Deep Audio Scan** (audio-payload SHA-256 hash + FFmpeg speech-cadence acoustic fingerprinting).
- Supports **Keep Best Audio**, **Merge Tracks**, **Uncombine**, **Not a Duplicate** dismiss/restore, and safe Recycle Bin cleanup.

### Per-Book Android Wi-Fi Sync, USB, Audiobookshelf &amp; Portable Backups
- **Conflict-Safe 2-Way Wi-Fi Sync:** Pair once via LAN auto-discovery + 6-digit PIN, toggle **Allow Sync** per book, trigger targeted **Sync with `<Phone>`** or 1-click **Send to Phone**, and pick exactly which categories sync via **Sync Options**.
- **USB (ADB / MTP), Wi-Fi (ADB) &amp; Audiobookshelf:** Browse/transfer via USB or Wireless Debugging, or connect to a self-hosted **Audiobookshelf** server for streaming, offline downloads, and progress sync.
- **Listening Stats, Backups, Soundwave Cache Export &amp; Manual Updates:** 7-Day bar chart + **30-Day listening heatmap**, Library Overview, Top Authors &amp; Narrators, 6 bundled offline languages (`EN`, `PT`, `ES`, `FR`, `DE`, `IT`), portable JSON library backups, **Soundwave Cache Backup &amp; Restore** (`.tomeva-wavecache`) for effortless PC migration, manual **Check for Updates** in About, and safe 2-step Library Reset.

---

## Supported Formats

| Category | Extension(s) | Metadata, Chapters &amp; Text | Native Playback / Reader | DRM Detection |
|---|---|:---:|:---:|:---:|
| **MPEG-4 &amp; AAC Audiobook** | `.m4b`, `.m4a`, `.mp4`, `.aac` | Nero `chpl`, QuickTime tracks, `.cue`/Libby &amp; `*_meta.xml` | Yes (DRM-free) | FairPlay / CENC |
| **MP3** | `.mp3` | ID3v2 `CHAP`, OverDrive XML &amp; folder chapters | Yes | OverDrive Watermark |
| **Opus / Ogg / WebM / MKA** | `.opus`, `.ogg`, `.oga`, `.webm`, `.mka` | Vorbis `CHAPTER001`, `METADATA_BLOCK_PICTURE` &amp; `metadata.json` | Yes | — |
| **FLAC / WAV** | `.flac`, `.wav` | Vorbis/RIFF tags &amp; multi-file chapter folders | Yes | — |
| **Audible** | `.aax`, `.aaxc`, `.aa` | Title, author, narrator, cover, chapters | Locked (DRM) | Audible AES-128 / Voucher / Legacy |
| **Read-Along &amp; Subtitles** | `.epub`, `.djvu`, `.txt`, `.srt` | Chapters, bookmarks, OCR text &amp; timed captions | Full-screen Reader &amp; CC | — |

---

## Support

Tomeva for Windows is **100% free** with no ads, accounts, or subscriptions. If Tomeva saves you time organizing and enjoying your audiobook library, you can support ongoing development with a one-time tip on Ko-fi:

<p>
  <a href="https://ko-fi.com/eppog"><img src="https://img.shields.io/badge/Support%20Tomeva%20on-Ko--fi-ff5e5b?style=for-the-badge" alt="Support Tomeva on Ko-fi" /></a>
</p>

---

## Documentation &amp; Links

- [**Tomeva for Android (Coming Soon — Google Play)**](https://eppog.github.io/Tomeva/#sync) — Standalone Android audiobook player (with optional 2-way Windows sync) &amp; Closed Testing
- [**User Guide &amp; How-Tos**](docs/USER_GUIDE.md) — Walkthrough of every feature and workflow
- [**Frequently Asked Questions (FAQ)**](docs/FAQ.md) — Privacy, folder layout, DRM, duplicates, Read-Along &amp; migration
- [**Troubleshooting Guide**](docs/TROUBLESHOOTING.md) — Fixes for scanning, playback, Soundwave, Whisper, Wi-Fi sync, Cast, and USB
- [**Privacy Policy**](docs/PRIVACY_POLICY.md) — Local-only storage, permissions, Wi-Fi sync &amp; optional lookups
- [**Open-Source Notices**](THIRD_PARTY_LICENSES.txt) — Third-party licenses (FFmpeg, Whisper, DjVu ZP/BZZ, Electron, fonts)
- [**Changelog**](CHANGELOG.md) — Version history
- [**Report a Bug / Request a Feature**](https://github.com/eppog/Tomeva/issues)

---

## License &amp; Credits

Created by **eppog**. Copyright © 2026 **eppog**. All Rights Reserved. See [LICENSE](LICENSE) for terms of use.
