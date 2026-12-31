# Tomeva User Guide &amp; How-Tos

A complete manual for organizing, editing, reading along, converting, listening, casting, and syncing your local audiobook library with **Tomeva for Windows (v1.4.0)**.

## Table of Contents
1. [Adding &amp; Organizing Your Library](#1-adding--organizing-your-library)
2. [Recommended Folder Layout](#2-recommended-folder-layout)
3. [Browsing, Searching, Filtering &amp; Listening Stats](#3-browsing-searching-filtering--listening-stats)
4. [Center-Stage Book View, Charms &amp; Right Inspector](#4-center-stage-book-view-charms--right-inspector)
5. [Editing Book Details, Online Lookup &amp; Soundwave Chapter Studio](#5-editing-book-details-online-lookup--soundwave-chapter-studio)
6. [Convert, Embed &amp; Export Studio](#6-convert-embed--export-studio)
7. [10-Band Audio Studio, Player, Bookmarks &amp; A–B Repeat](#7-10-band-audio-studio-player-bookmarks--ab-repeat)
8. [EPUB, DjVu &amp; Text Read-Along + Offline Whisper `.srt`](#8-epub-djvu--text-read-along--offline-whisper-srt)
9. [Collections, Multi-Select &amp; Smart Duplicates](#9-collections-multi-select--smart-duplicates)
10. [Google Cast TV, Windows ↔ Android Sync &amp; Audiobookshelf](#10-google-cast-tv-windows--android-sync--audiobookshelf)
11. [Settings, Themes, Backups, Soundwave Cache &amp; Updates](#11-settings-themes-backups-soundwave-cache--updates)

---

## 1. Adding &amp; Organizing Your Library

1. Click **+ Import → Add Folder** in the top bar (or click `+` next to **Folders** in the left sidebar) to watch an audiobook root folder. You can add as many folders across as many drives as you like.
   - **Nested-folder protection:** If you add a parent folder that contains previously added subfolders, Tomeva automatically **consolidates** the nested roots into the parent folder so nothing is ever double-scanned (and keeps all your edits, notes, progress, and collections intact).
2. Or click **+ Import → Import Files** to import individual files. Selecting multiple chapter files at once automatically groups them into a single audiobook entry.
3. Tomeva automatically groups chapters into **one entry per audiobook**:
   - Single-file containers (`Book.m4b`, `Book.mp4`, `Book.aac`, `Book.opus`, `Book.webm`, `Book.mka`, `Book.aax`, `Book.aaxc`, `Book.aa`, `Book.mp3`) appear as one book with embedded chapters.
   - Multi-file folders (`Author/Book/01.mp3`, `02.mp3`, …) and multi-disc folders (`CD1/`, `Disc 1/`) collapse into one book with ordered chapters.
   - Multi-part `.m4b` files (including chapter-range splits like `Book_01-16.m4b` &amp; `Book_17-31.m4b`) combine their chapters seamlessly into one book.
   - **Smart Multi-Quality Deduplication:** If an Archive.org or LibriVox folder contains both `.m4b` and extra `.mp3`/`.ogg` copies of the same recording, Tomeva automatically selects the best format, filters out Archive.org spectrogram PNGs from cover art, and offers a safe Recycle Bin cleanup banner for the unused copies.
   - **Offline Sidecar Import:** Reads Audiobookshelf **`metadata.json`** and Archive.org/LibriVox **`*_meta.xml`** sidecars to fill missing metadata without overwriting your edits.
4. Click **Rescan** in the top bar anytime you add or remove files on disk:
   - **Incremental:** Unchanged folders skip heavy audio re-parsing and finish in milliseconds.
   - **Self-healing &amp; non-destructive:** Automatically repairs stale/out-of-bounds chapters while never overwriting your edits, ratings, notes, bookmarks, collections, covers, or playback progress.

---

## 2. Recommended Folder Layout

Tomeva **does not** force you to rename or move files on disk:

- **Single-file audiobooks (`.m4b`, `.opus`, `.aax`):** Work cleanly anywhere — including flat `Audiobooks/` or `Audiobooks/Author/` folders.
- **Multi-file chapter audiobooks (`.mp3`, `.wav`, `.flac`, `.ogg`):** **Recommended:** give each multi-file audiobook its own folder so chapters from two different books never mix together and companion cover art (`cover.jpg`, `folder.jpg`) or Read-Along eBooks (`.epub`, `.djvu`) auto-attach to the right book:

```text
Audiobooks/
├── Dune.m4b
└── Brandon Sanderson/
    └── The Way of Kings/
        ├── cover.jpg
        ├── The Way of Kings.epub
        ├── 01 - Prelude.mp3
        └── 02 - Prologue.mp3
```

---

## 3. Browsing, Searching, Filtering &amp; Listening Stats

- **Instant Search:** Type in the top bar to match across titles, subtitles, authors, narrators, series, publishers, genres, formats, ISBN, and ASIN.
- **Collapsible Sidebar Sections:** Jump between **All Audiobooks**, **Continue Listening**, **Missing Info**, **DRM Protected**, **Favorites**, **Finished**, **Duplicates**, custom **Collections**, **Folders**, and **Devices &amp; Sync**. Hover any section header to reveal its collapse chevron cleanly.
- **Library Header Controls:** Filter by format (`M4B`, `MP3`, `OPUS`, `FLAC`, `AAX`, etc.), sort by Title, Author, Reader, Rating, Length, Recently Played, or Recently Added, and switch between **Grid** (with cloth-bound placeholder covers when a book has no cover art, status badges &amp; 16-color collection outlines) and sortable **Table** view.
- **Listening Statistics:** Click **Listening Stats** in the sidebar to view your **7-Day listening bar chart**, **30-Day listening heatmap**, Library Overview, and **Top Authors &amp; Narrators**.
- **Resizable &amp; Draggable Workspace:** Drag dividers between panes (double-click to reset). Drag any modal window — including Settings, Audio Studio/EQ, and Duplicates — by its title bar (double-click to recenter).

---

## 4. Center-Stage Book View, Charms &amp; Right Inspector

Click any audiobook card or row to open it in the **Center-Stage View**:

- **Top Bar:** Gold back chevron (`‹`, or press `Esc`), **Favorite** heart, **Finished** checkmark, **Allow Sync** toggle, **Read-Along** launch (when an eBook is attached), and **`⋯`** to open the inline **Metadata &amp; Chapters** studio.
- **Hero Stage &amp; Charms:** Large centered uncropped cover (or deterministic cloth-bound placeholder cover — hover to click **Change Cover**), format badge (`M4B`, `MP3`, `OPUS`, `FLAC`), and interactive charms:
  - **Physical Media (`+ Media`):** Tag the physical edition your copy came from (`CD`, `MP3 CD`, `Cassette`, `Vinyl`, `Reel-to-Reel`, `Playaway`, `Radio`, or `Digital`).
  - **Audiobook Source (`+ Source`):** Choose where the audiobook originated (`Audible US/UK/CA/AU`, `LibriVox`, `Archive.org`, `Apple Books`, `Apple iTunes`, `Storytel`, `Goodreads`, `Google Books`, `Open Library`, `MusicBrainz`, `FantLab`, or `Wikipedia`). With **Fetch &amp; apply metadata on select** checked, picking a source immediately fetches and applies matching metadata, cover art, and chapters — plus a 1-click **Re-fetch** option anytime.
  - **Collections (`+ Collection`):** Assign the book to one or more color-coded shelves.
- **Redundant Folder Files Banner:** When a folder contains unused lower-quality audio copies alongside the active audiobook (e.g., Archive.org/LibriVox MP3s next to M4B), a warm amber banner lets you inspect and safely move the redundant files to the Windows Recycle Bin.
- **Chapters List:** Highlights the currently playing chapter with a **Play** icon, labels **Starts** and **Duration** clearly, nests chapters under **Book / Part** headers, and displays section badges (`Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`). Click any chapter to jump playback directly.

### Collapsible Right Inspector
Hover over the right pane to reveal collapse chevrons and the close button (`×`). When hidden, a compact vertical **INSPECTOR** rail restores it anytime:
- **Overview:** Synopsis, personal 5-star rating, technical specs (format, bitrate, sample rate, channels, size, DRM status, ASIN/ISBN), unique color-coded genre pills, and expandable file/track list.
- **Read-Along &amp; Subtitles:** Attach `.epub`, `.djvu`, or `.txt` eBooks, open the Full-Screen Read-Along Reader, launch **Generate `.srt` from eBook**, or click **Load `.srt`** (supporting **multi-file selection** so you can load an entire folder of per-chapter `.srt` files in one step, naturally sorted).
- **Notes:** Dedicated **Characters**, **Locations**, and **General Notes** fields that auto-save non-destructively (and sync with Read-Along highlights).
- **Bookmarks:** View color-coded timestamped bookmarks (6 colors) and click any entry to jump straight back.
- **Transfer &amp; File:** **Convert, Embed &amp; Export**, **Send to `<Phone>`**, **Show in Explorer**, **Uncombine** (on merged entries), or **Remove from Library** (removes from Tomeva's database only — never deletes files).

---

## 5. Editing Book Details, Online Lookup &amp; Soundwave Chapter Studio

Click **`⋯`** on any book (or card/row) to open the **Inline Center-Stage Studio** with three tabs:

### Tab 1: Metadata &amp; Style
- **Quick Text Cleanup:** Collapsible 1-row bar with **`Title Case`**, **`Sentence Case`**, and **`Cleanup Only`** plus checkboxes (`Book title`, `Author / Reader / Series`, `Strip (Unabridged) & [tags]`, `Replace _ with spaces`).
- **Manual Fields:** Edit Title, Subtitle, Author, Reader, Series, Book #, Publisher, Release Year, Language, Genres, ISBN, ASIN, **Source Media**, **Preferred Audiobook Source**, and Synopsis, or click **Change Cover**. All edits are 100% non-destructive.

### Tab 2: Edit &amp; Build Chapters
- **Collapsible Soundwave Analyzer:**
  - Click **`Soundwave`** to collapse or expand the waveform anytime so you have full room for long chapter tables.
  - Status pill outside the toggle shows **`✓ Cached`** when the local high-res peak index is ready (or **`Indexing N%`** while building in the background).
  - Use **`−` / `Zoom ▾` / `+`** (or mouse scroll) to zoom from full book down to a 10-second window, **`< Playhead >`** to pan, left-click to seek (or click while focused on a row's `From`/`To` input to fill it instantly), drag to select a range, or **right-click** to drop cyan `START` and magenta `END` pins.
  - **Compact Player &amp; Timeline:** Play/Pause, `-10s` / `+10s`, chapter timeline scrubber, and **`+ Add @ <time>`** to drop a chapter marker right at the playhead.
- **Fused 3-Tool Toolbar + `Export ▾`:**
  - **`Get Chapters`:** One tabbed drawer with **`From eBook`** (import titles or estimate &amp; silence-snap timestamps from `.epub`, `.djvu`, or `.txt`), **`Paste / File`** (`.txt`, `.cue`, `openbook.json`, `libby.txt`), **`Silence Scan`** (auto-detect long pauses), and a **`Fetch Online ↗`** jump button.
  - **`Rename` (Template Mode &amp; Find/Replace):** Pick a 1-click starter pill (`Chapter 1: Title`, `Title Only`, `I. Title`, `01. Title`, `Chapter One: Title`, `Numbers Only`) or write your own template with tokens (`{n}`, `{0n}`, `{roman}`, `{word}`, `{title}`, `{raw}`), Start #, casing mode, and `Skip Prologue / Intro / Credits`. Automatically cleans stacked double numbering (e.g. `01 - I. Title` → `Chapter 1: Title` or `Title`), shows a live before/after preview, and includes a collapsible **`Find & Replace ▾`** row.
  - **`Timing`:** **Shift Markers** (nudge all markers except Ch 1 by `±1s / ±5s / ±15s` or custom seconds) and **Split Equal** (by fixed duration or part count, with waveform preview).
  - **`Export ▾`:** Save your chapter list as `.txt` or `.cue`.
- **Clean Chapters Table:** Quiet `Type` selector (`Chapter`, `Book`, `Part`, `Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`), wide editable title field, `From`/`To` timestamps (with `Link To ↔ Next From`), length, **`▶`** audition button (-4s pre-roll), and **`⋯`** row menu (*Set Start @ Playhead*, *Split Chapter in Half*, *Insert Above/Below*, *Merge with Previous*, *Delete Chapter*).

### Tab 3: Search Online (15 Catalogs)
- Searches **Audible (US/UK/CA/AU) + Audnexus**, **LibriVox** (including full chapter lists), **Archive.org**, **Apple Books**, **Apple iTunes**, **Storytel**, **Goodreads**, **Google Books**, **Open Library**, **MusicBrainz**, **FantLab**, and **Wikipedia** in parallel.
- Pick any match, check exactly which fields/cover/chapters to apply, or use **Batch Auto-Fill Missing Info** from the library toolbar to enrich multiple books at once.

---

## 6. Convert, Embed &amp; Export Studio

Open **Right Inspector → Transfer &amp; File → Convert, Embed &amp; Export** (or the library action menu):
- **Keep Original (Lossless Embed):** Writes your edited metadata, cover art, and chapters losslessly into a clean copy without re-encoding audio.
- **Convert to Opus (`.opus`):** Converts any DRM-free book (`M4B`, `M4A`, `MP3`, `FLAC`, `WAV`, `OGG`) into compact, speech-tuned `.opus` with portable embedded Vorbis `CHAPTER001` chapters and `METADATA_BLOCK_PICTURE` cover art — with live estimated output size.
- **Create Chapterized M4B (`.m4b`):** Merges multi-file folders or re-packages any DRM-free book into a single chapterized `.m4b` with embedded artwork and tags.
- **Safe Output Options:** Choose your target folder, optionally copy attached eBooks and portable `.tomevapks` waveforms alongside, and optionally move originals to the Windows Recycle Bin once verified.

---

## 7. 10-Band Audio Studio, Player, Bookmarks &amp; A–B Repeat

- **Precision SeekBar:**
  - Hover anywhere along the bar to preview the timestamp and chapter title; toggle **Book / Chapter** on the left to zoom into the current chapter; click the right-side timestamp to toggle **Remaining** vs. **Total**.
  - **6-Color Bookmark Pins:** Drop timestamped bookmarks in 6 colors that appear as clickable pins right on the SeekBar.
  - **A–B Repeat:** Set green **`A`** and **`B`** loop points directly from the Player Bar (works across multi-file MP3 chapter boundaries too) for language study or favorite passages.
- **Playback Controls:** Previous/Next Chapter, customizable Rewind/Forward skip buttons, Play/Pause (`Space`), per-book Speed (`0.75×–2.5×`), Sleep Timer (`15 / 30 / 45 / 60 min` or **End of Chapter**), Skip Intro/Outro, Auto-Play Next Book, **CC Subtitle Styling** popover (font, size, text &amp; background color), and Volume/Mute.
- **10-Band ISO Audio Studio (Equalizer):** Click the EQ icon in the Player Bar to open the draggable Audio Studio window with 10 ISO bands (`32 Hz` – `16 kHz`), live smooth brass response curve, **Voice Leveler**, **De-Esser** (`6.8 kHz`), **Volume Boost (`0 to +15 dB`)**, **Skip Silence**, **Noise Reduction**, **Pitch Shift (`-6` to `+6` st)**, **L/R Balance**, **Mono**, **7 built-in audiobook presets**, and saved custom **Sound Profiles**.

---

## 8. EPUB, DjVu &amp; Text Read-Along + Offline Whisper `.srt`

- **Supported eBooks:** Attach **`.epub`**, **`.djvu`** (native pure-TypeScript DjVu v3 decoder with `NAVM` bookmarks, plus Archive.org `*_djvu.xml` / `*_djvu.txt`), or **`.txt`** files from the Right Inspector (Tomeva also auto-discovers `.epub` and `.djvu` files inside a book's folder).
- **Full-Screen Read-Along Reader:** Switch between **1-Page** and **2-Page Book Spread**, choose from **6 fonts** and **Dark / Sepia / Light** paper themes, calibrate audio-to-text cadence, control playback from the minified player bar, and highlight words or passages directly into your Inspector Notes.
- **Offline Whisper `v1.9.6` eBook → `.srt` Alignment:** Generate synchronized `.srt` captions 100% locally on your CPU by aligning local Whisper timestamps onto your clean `.epub`/`.djvu`/`.txt` text (supports spelled-out headings like `Book One` ↔ `Book 1`, per-chapter or combined `.srt` output).
- **Multi-SRT Loading:** Already have per-chapter `.srt` files? Click **Load `.srt`** in the Inspector and select all of them at once.

---

## 9. Collections, Multi-Select &amp; Smart Duplicates

### Collections &amp; Multi-Select
- Click `+` next to **Collections** in the sidebar to create a shelf with one of **16 unique accent colors** (cards show matching colored outlines).
- Click **Select** in the library header to multi-select books, then add them to existing collections, create a new collection, send them to your phone, or batch-edit metadata.
- Deleting a collection only removes the shelf — your audiobooks remain untouched.

### Smart Duplicates &amp; Deep Audio Scan
Open **Duplicates** in the sidebar (or **Settings → Library → Duplicate Audiobooks**) to review:
- **Redundant Folder Files** (multi-quality Archive.org/LibriVox bundles with safe 1-click Recycle Bin cleanup).
- **Cross-Library Duplicates** detected via **ASIN/ISBN**, **Title &amp; Author** (with ±15% runtime and narrator guards), **Exact File**, **Chapter Structure Fingerprinting**, **Exact-Runtime Cross-Format Match**, and **Multi-Part / Split-Disc** detection.
- **Deep Audio Scan:** Click **Deep Audio Scan** for on-demand audio-payload SHA-256 hashing and FFmpeg speech-cadence acoustic fingerprinting to catch identical recordings even when tags and formats differ completely.
- Choose **Keep Best Audio** (merges all metadata, furthest progress, notes, bookmarks, ratings &amp; collections into one entry) or **Merge Tracks** (joins split parts sequentially), dismiss false positives with **Not a Duplicate**, or click **Uncombine** in the Right Inspector anytime (automatic `library.pre-combine-*.json` backups are saved before every merge).

---

## 10. Google Cast TV, Windows ↔ Android Sync &amp; Audiobookshelf

### Google Cast &amp; Tomeva TV Receiver (`v9`)
- Click the **Cast** icon in the Player Bar to discover Chromecast &amp; Google TV devices on your local Wi-Fi.
- Streams DRM-free audiobooks, cover art, chapters, **Up Next** chapter previews, playback speed badge, and live `.srt` captions in Warm Espresso OLED-safe styling.

### Windows ↔ Android Sync (Wi-Fi, USB &amp; Wireless ADB)
**Tomeva for Android** works completely independently on your phone with local folders and Audiobookshelf—and when you also use Tomeva for Windows, open **Device Manager** in the sidebar to sync seamlessly:
- **Wi-Fi Sync:** Tomeva's local sync server auto-advertises on your LAN via mDNS/UDP. Pair once with **Tomeva for Android** using the persistent **6-digit Pairing PIN**, toggle **Allow Sync** per book, click **Sync with `<Phone>`** or **Send to Phone**, and customize exact categories in **Sync Options** (unchecked categories are never overwritten in either direction).
- **USB (ADB / MTP), Wi-Fi (ADB) &amp; Mounted Folders:** Scan USB or Wireless Debugging devices, or click **Mount Folder** to target any SD card or drive directly.

### Self-Hosted Audiobookshelf
- Connect to your own **Audiobookshelf** server in **Settings → Audiobookshelf** to browse libraries, stream, download offline copies, and sync listening progress (HTTPS enforced for non-LAN servers).

---

## 11. Settings, Themes, Backups, Soundwave Cache &amp; Updates

Click the gear icon in the top-right bar:
- **General:** **Language** (System Default, English, Português, Español, Français, Deutsch, Italiano), **Appearance** (Dark / Light), **Default Audiobook Catalog Source**, skip back/forward durations, default playback speed, Skip Intro/Outro, Auto-Play Next Book, and startup splash toggle.
- **Library:** Library stats, **Open Folder** (`%APPDATA%\tomeva\`), **Export / Restore** JSON library backups, **Soundwave Cache → Export / Import Backup** (`.tomeva-wavecache` with SHA-256 verification for moving to a new PC without re-indexing), **Rescan All**, **Duplicate Audiobooks**, and **Reset / Clear Library** (`Clear Library Only` vs. `Full Reset` behind a 2-step Danger confirmation — never touches your audio files).
- **Audiobookshelf:** Configure and manage your self-hosted Audiobookshelf connection.
- **About:** App version, manual **Check for Updates** (queries GitHub Releases only when you click), Supported Formats, quick links (**Releases**, **Tomeva for Android**, **User Guide**, **Privacy Policy**, **Support on Ko-fi**, **Report Issue** with sanitized `tomeva.log` diagnostics), and **Copy Diagnostics**.
