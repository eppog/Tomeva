<div align="center">
  <img src="assets/logo.png" alt="Tomeva Logo" width="128" height="128" />
  <h1>Tomeva</h1>
  <p><strong>A fast, modern, 100% local &amp; non-destructive desktop audiobook library manager, player, and Android companion sync hub for Windows.</strong></p>

  <p>
    <a href="https://github.com/eppog/Tomeva/releases"><img src="https://img.shields.io/badge/release-v1.3.0-f0a830?style=flat-square" alt="Release v1.3.0" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%20x64-0078d4?style=flat-square" alt="Windows x64" />
    <img src="https://img.shields.io/badge/languages-6%20bundled-34d399?style=flat-square" alt="6 Languages" />
    <img src="https://img.shields.io/badge/privacy-100%25%20local-a78bfa?style=flat-square" alt="100% Local" />
    <img src="https://img.shields.io/badge/files-non--destructive-38bdf8?style=flat-square" alt="Non-Destructive" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/freeware-All%20Rights%20Reserved-94a3b8?style=flat-square" alt="All Rights Reserved" /></a>
  </p>

  <p>
    <a href="https://eppog.github.io/Tomeva/">Website &amp; Downloads</a> ·
    <a href="#download-for-windows">Windows</a> ·
    <a href="#features">Features</a> ·
    <a href="#supported-formats">Formats</a> ·
    <a href="docs/USER_GUIDE.md">User Guide</a> ·
    <a href="docs/FAQ.md">FAQ</a> ·
    <a href="docs/TROUBLESHOOTING.md">Troubleshooting</a> ·
    <a href="docs/PRIVACY_POLICY.md">Privacy Policy</a> ·
    <a href="https://github.com/eppog/Tomeva/issues">Report an Issue</a>
  </p>
</div>

---

## Why Tomeva?

Most audiobook listeners end up with folders full of `.m4b`, `.mp3`, `.opus`, and `.aax` files scattered across drives — with inconsistent tags, multi-file chapter folders, and no clean way to organize, listen on desktop, and sync to Android without uploading everything to a cloud server.

**Tomeva** gives your local audiobook collection a calm, editorial desktop home:
- **Always Free on Windows** — No subscriptions, no ads, no accounts.
- **100% Local &amp; Private** — No cloud servers, no telemetry. Everything stays on your PC.
- **Strictly Non-Destructive** — Tomeva never renames, moves, or overwrites your audio files. All edits, notes, ratings, bookmarks, collections, covers, and playback positions live in `%APPDATA%\tomeva\library.json`.
- **Fast Incremental Scanning** — Watches your audiobook folders and skips unchanged files in milliseconds.

---

## Download for Windows

Download the latest Windows build from the [**GitHub Releases**](https://github.com/eppog/Tomeva/releases) page:

| Installer | Size | Best For |
|---|---|---|
| **`Tomeva-Setup-1.3.0.exe`** | ~106.9 MB | Standard Windows installation wizard with custom install path, Start Menu &amp; Desktop shortcuts, and clean uninstaller. |
| **`Tomeva-Portable-1.3.0.exe`** | ~96.5 MB | Standalone portable `.exe` — run directly from any folder or USB drive with zero installation. |

> **Windows SmartScreen note:** Tomeva is an independent app distributed without a paid code-signing certificate. If Windows Defender SmartScreen displays *"Windows protected your PC"* on first launch, click **More info → Run anyway**.

---

## Features

### Library &amp; Smart Scanning
- **Automatic Book Grouping:** Collapses multi-file folders (`01.mp3`, `02.mp3`, …), multi-disc sets (`CD1/`, `Disc 2/`), and multi-part `.m4b` files into **one clean entry per audiobook** with ordered chapters.
- **Binary DRM Inspection:** Parses MP4/M4B/AAX/AAXC headers to clearly identify DRM-free files vs. Audible AAX/AAXC, Apple FairPlay, and CENC.
- **Library Badges &amp; Search/Filter:** Quick badges on covers &amp; rows show **Favorite** (heart), **Finished** (green check), and **Listening** (amber headphones). Filter by All Audiobooks, Continue Listening, Missing Info, DRM Protected, Favorites, Finished, Collection, Watched Folder, or Audio Format, and switch between Grid and Table views.

### Center-Stage Book View, Inline Editor &amp; Resizable Inspector
- **Clean Floating Workspace:** Drag-resizable left sidebar and hover-reveal collapsible right inspector pane.
- **Overview &amp; Technical Details:** Synopsis, personal 5-star rating, color-coded genre pills, bitrate/codec/channel/file-size details, and expandable track/path viewer.
- **Chapter Hierarchy &amp; Role Badges:** Highlights the active chapter with a **Play** icon, labels `Starts` and `Duration` columns clearly, and organizes chapters under **Book / Part** headers with role badges (`Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`).
- **Structured Notes:** Dedicated **Characters**, **Locations**, and **General Notes** cards that auto-save as you listen.
- **Inline Center-Stage Metadata &amp; Chapter Editor (`⋯`):** Click **`⋯`** to open the inline editor directly inside Center Stage (no popup overlay) to edit metadata, cover art, and manual chapters (**From–To** timestamps, `+ Insert Above/Below`, `.txt`/`.cue`/`.json` TOC upload, **Shift / Split**, timeline scrubber, **Book / Part** role tags, and `.txt`/`.cue` export) — 100% non-destructive.

### Collections &amp; Duplicate Management
- **16-Color Collections with Card Outlines:** Organize books into custom shelves using 16 unique non-repeating colors; collection books display matching colored outlines on their library cards. Use **Select** mode to add multiple books to existing collections or create a new collection in one step.
- **Duplicate Detection, Combine &amp; Uncombine:** Automatically spots duplicates by **ASIN/ISBN**, **normalized Title &amp; Author** (with ±15% runtime and narrator safeguards so Abridged vs. Unabridged or different narrators are never falsely merged), or **identical file size &amp; duration**.
  - **Keep Best Audio** combines metadata, cover, progress, notes, bookmarks, ratings, and collections into one unified entry and suppresses the duplicate on future rescans.
  - **Merge Tracks** joins split multi-part files into one continuous multi-part audiobook.
  - **Uncombine** restores merged entries anytime in one click (and every combine saves an automatic safety backup).

### Desktop Audiobook Player
- **Full-Width Enhanced SeekBar:** Toggle between **Book** and **Chapter** zoom, view chapter tick markers and bookmark pins, and hover anywhere to preview timestamp and chapter name.
- **Essential Controls:** Per-book playback speed (`0.75x–2.5x`), configurable skip back/forward intervals, sleep timer (`15 / 30 / 45 / 60 min` or **End of Chapter**), quick bookmarks, volume/mute, and `Space` play/pause.

### Android Companion Sync &amp; USB Device Manager
- **Streamlined Status Hub &amp; 1-Click Send to Phone:** Once paired with **Tomeva for Android**, IP/PIN and USB panels stay tucked away cleanly behind quick toggles, putting your paired phone and a searchable **Send Books to `<Phone>` (Wi-Fi)** picker front and center.
- **Full 2-Way Local Wi-Fi Sync with Sync Options:** Conflict-safe 2-way Wi-Fi sync with **Sync Now** directly from Windows or Android and configurable **Sync Options** on both sides — choose exactly whether to sync playback progress &amp; status (`New` / `Started` / `Finished`), bookmarks, ratings, favorites, collections, basic metadata &amp; chapters, and cover art (unchecked items are never overwritten in either direction). Connecting **Tomeva Pro for Android** also unlocks automatic background sync, **Book Notes**, extended metadata, listening statistics sync, and fast on-the-fly Opus transfers.
- **USB (ADB / MTP), Wi-Fi (ADB) &amp; Mounted Folders:** Browse audiobooks on a plugged-in or Wireless-Debugging phone, SD card, or custom folder, free up space, and copy books with cover art and metadata manifests.

### Themes, Languages, Backups &amp; Reset
- **Dark &amp; Light Mode:** Instant one-click theme switcher in the top bar.
- **6 Bundled Offline Languages:** English, Português, Español, Français, Deutsch, and Italiano (with System Default auto-detection).
- **Documentation &amp; Companion Access:** Direct links in **Settings → About** (`Releases`, `Tomeva for Android`, `User Guide`, `Privacy Policy`, `Report Issue`), **Devices &amp; Sync** (`Tomeva for Android`), and one-click `Copy Diagnostics`.
- **Backup, Restore &amp; Clean Reset:** Export or restore your full library metadata, collections, notes, ratings, and progress as a portable JSON file (with automatic pre-restore safety copies), or use **Settings → Library → Reset / Clear Library** (with a two-step **Danger** confirmation prompt) to start fresh without ever touching your audio files on disk.

---

## Supported Formats

| Format | Extension(s) | Metadata &amp; Chapters | Native Playback | DRM Detection |
|---|---|:---:|:---:|:---:|
| **MPEG-4 & AAC Audiobook** | `.m4b`, `.m4a`, `.mp4`, `.aac` | Embedded Nero &amp; QuickTime chapters + tags | Yes (DRM-free) | FairPlay / CENC |
| **MP3** | `.mp3` | Basic tags + multi-file chapter folders | Yes | — |
| **Opus / Ogg / WebM / MKA** | `.opus`, `.ogg`, `.oga`, `.webm`, `.mka` | Vorbis/Matroska tags + `metadata.json` sidecars | Yes | — |
| **FLAC / WAV** | `.flac`, `.wav` | Tags + multi-file chapter folders | Yes | — |
| **Audible** | `.aax`, `.aaxc`, `.aa` | Title, author, narrator, cover, chapters | Locked (DRM) | Audible AES-128 / Voucher / Legacy |

---

## Recommended Folder Structure

Tomeva **does not** force you to reorganize your files on disk:

```text
Audiobooks/
├── Dune.m4b                         # Single-file books work cleanly in flat folders
├── Project Hail Mary.opus
└── Arthur Conan Doyle/
    └── Sherlock Holmes/             # Recommended: own folder for multi-file chapter books
        ├── cover.jpg
        ├── 01 - A Scandal in Bohemia.mp3
        └── 02 - The Red-Headed League.mp3
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Space` | Play / Pause active audiobook |
| `Esc` | Close open modal, popover, or return to library grid |

---

## Documentation &amp; Support

- [**Tomeva for Android (Google Play)**](https://play.google.com/store/apps/details?id=com.tomeva.android) — Android mobile companion app
- [**User Guide &amp; How-Tos**](docs/USER_GUIDE.md) — Walkthrough of every feature and workflow
- [**Frequently Asked Questions (FAQ)**](docs/FAQ.md) — Privacy, folder layout, DRM, duplicates, migration
- [**Troubleshooting Guide**](docs/TROUBLESHOOTING.md) — Fixes for scanning, playback, Wi-Fi sync, and USB
- [**Privacy Policy**](docs/PRIVACY_POLICY.md) — Local-only storage, permissions, Wi-Fi sync &amp; optional lookups
- [**Changelog**](CHANGELOG.md) — Version history
- [**Report a Bug / Request a Feature**](https://github.com/eppog/Tomeva/issues)

---

## License &amp; Credits

Copyright © 2026 **eppog**. All Rights Reserved. See [LICENSE](LICENSE) for terms of use.
