# Tomeva User Guide &amp; How-Tos

A plain-English guide to organising, editing, reading along, converting, merging, listening, casting, and syncing your audiobook library with **Tomeva for Windows (v1.4.1)**.

## Table of Contents
1. [Adding &amp; Organising Your Library](#1-adding--organising-your-library)
2. [Folder Layout Tips](#2-folder-layout-tips)
3. [Browsing, Searching, Filtering &amp; Listening Stats](#3-browsing-searching-filtering--listening-stats)
4. [Book View, Badges &amp; Details Panel](#4-book-view-badges--details-panel)
5. [Editing Book Details, 15 Online Sources &amp; Chapter Editor](#5-editing-book-details-15-online-sources--chapter-editor)
6. [Convert, Merge &amp; Export Files](#6-convert-merge--export-files)
7. [Audio Studio (Equalizer), Player, Bookmarks &amp; A–B Loop](#7-audio-studio-equalizer-player-bookmarks--ab-loop)
8. [Read-Along eBooks &amp; Automatic Offline Subtitles](#8-read-along-ebooks--automatic-offline-subtitles)
9. [Collections, Multi-Select &amp; Duplicate Finder](#9-collections-multi-select--duplicate-finder)
10. [6-Language TV Casting, Android Sync &amp; Audiobookshelf](#10-6-language-tv-casting-android-sync--audiobookshelf)
11. [Settings, Themes, Backups, Waveform Cache &amp; Updates](#11-settings-themes-backups-waveform-cache--updates)

---

## 1. Adding &amp; Organising Your Library

1. Click **+ Import → Add Folder** in the top bar (or click `+` next to **Folders** in the left sidebar) to watch an audiobook folder. You can add as many folders across as many drives as you want.
   - **No double-scanning:** If you later add a parent folder that already contains a watched subfolder, Tomeva automatically merges them cleanly while keeping all your edits, notes, progress, and collections intact.
2. Or click **+ Import → Import Files** to add individual audio files. Picking multiple chapter files at once automatically combines them into one audiobook.
3. Tomeva groups chapters into **one clean entry per audiobook**:
   - Single-file audiobooks (`Book.m4b`, `Book.m4a`, `Book.mp4`, `Book.aac`, `Book.opus`, `Book.webm`, `Book.mka`, `Book.aax`, `Book.aaxc`, `Book.aa`, `Book.mp3`) appear as one book with their chapters ready to jump to.
   - Multi-file folders (`Author/Book/01.mp3`, `02.mp3`, … or `.m4a` / `.flac` tracks) and multi-disc folders (`CD1/`, `Disc 1/`) combine into one book in chapter order.
   - Multi-part `.m4b` files (like `Part 1.m4b` &amp; `Part 2.m4b` or chapter ranges `01-16` &amp; `17-31`) combine into one book automatically.
   - **Archive.org &amp; LibriVox cleanup:** If a downloaded folder contains several audio qualities of the same book (like `.m4b` plus extra `.mp3` copies), Tomeva automatically selects the best quality, reads the included book info file, ignores audio-graph images when picking cover art, and offers a safe one-click banner to move the unused extra files to your Recycle Bin.
   - **Included info files:** Reads Audiobookshelf `metadata.json` and Archive.org/LibriVox `*_meta.xml` files to fill in missing details without overwriting your own edits.
4. Click **Rescan** in the top bar whenever you add or remove files on disk. Unchanged folders are skipped so rescans finish quickly, broken chapter lists repair themselves, and your personal edits, notes, bookmarks, covers, and progress are never overwritten.

---

## 2. Folder Layout Tips

Tomeva **never** forces you to rename or rearrange files on disk:

- **Single-file audiobooks (`.m4b`, `.m4a`, `.opus`, `.aax`):** Work cleanly anywhere—including a single flat `Audiobooks/` or `Audiobooks/Author/` folder.
- **Multi-file chapter audiobooks (`.mp3`, `.m4a`, `.wav`, `.flac`, `.ogg`):** Give each multi-file book its own folder so chapters from different books never mix together and companion cover images (`cover.jpg`, `folder.jpg`) or Read-Along eBooks (`.epub`, `.djvu`) attach automatically:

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

- **Instant Search:** Type in the top bar to search across titles, subtitles, authors, narrators, series, publishers, genres, formats, ISBN, and ASIN.
- **Collapsible Sidebar:** Jump between **All Audiobooks**, **Continue Listening**, **Missing Info**, **DRM Protected**, **Favorites**, **Finished**, **Duplicates**, custom **Collections**, **Folders**, and **Devices &amp; Sync**. Hover over any section title to reveal its collapse arrow.
- **Library Controls:** Filter by file format (`M4B`, `MP3`, `OPUS`, `FLAC`, `AAX`, etc.), sort by Title, Author, Reader, Rating, Length, Recently Played, or Recently Added, and switch between **Grid** (with classic woven book-cloth placeholder covers when artwork is missing, status badges &amp; 16-colour collection borders) and sortable **Table** view.
- **Listening Stats:** Click **Listening Stats** in the sidebar to view your **7-day chart**, **30-day calendar heatmap**, Library Overview, and **Top Authors &amp; Narrators**.
- **Flexible Layout:** Drag panel borders to resize them (double-click to reset). Drag any popup window—including Settings, the Audio Studio, and Duplicates—by its title bar to move it anywhere on screen (double-click its header to recenter).

---

## 4. Book View, Badges &amp; Details Panel

Click any audiobook to open its full **Book View**:

- **Top Controls:** Back arrow (`‹`, or press `Esc`), **Favorite** heart, **Finished** checkmark, **Allow Sync** switch, **Read-Along** button (when an eBook is attached), and **`⋯`** to open the inline editor.
- **Cover &amp; Badges:** Large uncropped cover (hover to click **Change Cover**), format badge (`M4B`, `MP3`, `OPUS`, `FLAC`), and interactive tags:
  - **Physical Source Media (`+ Media`):** Record where your copy came from with 8 classic media badges (`Audio CD`, `MP3 CD`, `Cassette Tape`, `Vinyl LP`, `Reel-to-Reel`, `Playaway`, `Radio / Broadcast`, or `Digital Release`)—synced two-way with Tomeva for Android.
  - **Origin Catalog (`+ Source`):** Pin the book's preferred catalog (`Audible`, `LibriVox`, `Archive.org`, `Apple Books`, `Storytel`, `Goodreads`, etc.). With **Fetch &amp; apply metadata on select** ticked, choosing a source immediately pulls matching details, covers, and chapters—with a 1-click **Re-fetch** option anytime, synced two-way with Android.
  - **Collections (`+ Collection`):** Add the book to one or more colour-coded shelves.
- **Extra Folder Files Banner:** If a folder has unused lower-quality audio copies sitting next to the main book, a banner lets you review and safely send those extra files to the Recycle Bin.
- **Chapters List:** Shows which chapter is playing, clear **Starts** and **Duration** times, **Book / Part** grouping, and section labels (`Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`). Click any chapter to jump right to it.

### Collapsible Details Panel (Inspector)
Hover over the right panel to collapse or close it; click the slim **INSPECTOR** tab on the edge to bring it back anytime:
- **Overview:** Summary, your 5-star rating, file details (format, quality, size, locked/DRM status, ASIN/ISBN), colour-coded genres, and expandable track list.
- **Read-Along &amp; Subtitles:** Attach `.epub`, `.djvu`, or `.txt` eBooks, open the Read-Along Reader, launch **Generate `.srt` from eBook**, or click **Load `.srt`** (you can pick **multiple `.srt` files at once** if you have one subtitle file per chapter).
- **Notes:** Dedicated **Characters**, **Locations**, and **General Notes** boxes that save automatically as you type (and link with highlights from the Read-Along Reader).
- **Bookmarks:** View colour-coded bookmarks (6 colours) and click any one to jump back to that exact moment.
- **Transfer &amp; File:** **Convert, Embed &amp; Export**, **Send to `<Phone>`**, **Show in Explorer**, **Uncombine** (for merged duplicates), or **Remove from Library** (removes from Tomeva only—never deletes your files).

---

## 5. Editing Book Details, 15 Online Sources &amp; Chapter Editor

Click **`⋯`** on any book to open the inline editor with three tabs:

### Tab 1: Metadata &amp; Style
- **Quick Text Cleanup:** One-row bar with **`Title Case`**, **`Sentence Case`**, and **`Cleanup Only`** plus checkboxes to strip `(Unabridged)` / `[tag]` clutter and replace underscores with spaces.
- **Manual Fields:** Edit Title, Subtitle, Author, Reader, Series, Book #, Publisher, Release Year, Language, Genres, ISBN, ASIN, **Source Media**, **Origin Catalog**, and Summary, or click **Change Cover**. None of these edits alter your audio files on disk.

### Tab 2: Edit &amp; Build Chapters
- **Collapsible Soundwave View:**
  - Click **`Soundwave`** anytime to tuck the waveform away and see more chapter rows.
  - The badge beside it shows **`✓ Cached`** once ready (or **`Indexing N%`** while building in the background).
  - Zoom from the whole book down to a 10-second window with **`−` / `Zoom ▾` / `+`** (or mouse scroll), pan with **`< Playhead >`**, click to jump (or click while focused on a chapter's `From`/`To` box to fill that time instantly), drag to select a section, or **right-click** to drop start and end markers.
  - Use **`+ Add @ <time>`** in the mini player to drop a chapter break right where you're listening.
- **Three Grouped Chapter Tools + `Export ▾`:**
  - **`Get Chapters`:** Pull chapter lists **`From eBook`** (`.epub`, `.djvu`, `.txt`, with optional silence snapping), **`Paste / File`** (`.txt`, `.cue`, `openbook.json`, `libby.txt`), **`Silence Scan`** (finds long pauses between chapters automatically), or click **`Fetch Online ↗`**.
  - **`Rename` (Template Mode &amp; Find/Replace):** Pick a ready-made style (`Chapter 1: Title`, `Title Only`, `I. Title`, `01. Title`, `Chapter One: Title`, `Numbers Only`) or build your own pattern with simple placeholders (`{n}`, `{0n}`, `{roman}`, `{word}`, `{title}`, `{raw}`). Automatically cleans doubled numbers (like `01 - I. Title`), shows a live preview before applying, can skip `Prologue` / `Intro` / `Credits`, and includes a collapsible **`Find & Replace ▾`** option.
  - **`Timing`:** **Shift Markers** (nudge all markers except Chapter 1 forward or back by seconds) and **Split Equal** (divide a book into equal parts by length or count).
  - **`Export ▾`:** Save your chapter list as a `.txt` or `.cue` file.
- **Responsive Chapter Rows:** Cleanly adapts to narrower windows with no horizontal clipping. Choose section types (`Chapter`, `Book`, `Part`, `Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`), edit titles and `From`/`To` times (with `Link To ↔ Next From` to keep neighbouring chapters aligned), press **`▶`** to preview a chapter transition, or open **`⋯`** (*Set Start @ Playhead*, *Split Chapter in Half*, *Insert Above/Below*, *Merge with Previous*, *Delete Chapter*).

### Tab 3: Search Online (15 Sources)
- Searches Audible (US/UK/CA/AU) + 10-region Audnexus chapters, **LibriVox** (including real readers, full chapter lists &amp; covers), **Archive.org**, Apple Books, Apple iTunes, Storytel, Goodreads, Google Books, Open Library, MusicBrainz, FantLab, and Wikipedia at the same time.
- Pick a match and choose exactly which details, cover, or chapters to apply—or use **Auto-Fill Missing Info** from the library bar to fill in many books at once.

---

## 6. Convert, Merge &amp; Export Files

Open **Details Panel → Transfer &amp; File → Convert, Embed &amp; Export**:
- **Keep Original (Embed Without Re-Encoding):** Saves your edited details, cover art, and chapters into a clean copy of your files with zero loss in audio quality.
- **Convert to Opus (`.opus`) — Individual or Single-File Merged (Upgraded in v1.4.1):** Shrinks large DRM-free books (`M4B`, `M4A`, `MP3`, `FLAC`, `WAV`, `OGG`) into compact, crisp `.opus` files while keeping chapters and cover art—showing an estimated output size beforehand. For multi-file books, tick **Merge all tracks into a single chapterized `.opus` file** to combine every chapter track (even across mixed sample rates or formats) into one neat `.opus` audiobook.
- **Create Chaptered M4B (`.m4b`) (Upgraded in v1.4.1):** Reliably merges multi-file audiobook folders (including `.mp3`, `.m4a`, `.flac`, `.ogg`, `.wav`, and mixed sample-rate or channel recordings) into one single `.m4b` audiobook with chapters, cover art, and book details embedded.
- **Always Non-Destructive:** Pick any destination folder, optionally copy linked eBooks and subtitles alongside, and optionally move the old originals to your Windows Recycle Bin only if you tick that box.

---

## 7. Audio Studio (Equalizer), Player, Bookmarks &amp; A–B Loop

- **Progress Bar:** Hover anywhere to preview the time and chapter name; switch **Book / Chapter** on the left to zoom into the current chapter; click the right-side time to toggle **Time Left** vs. **Total Length**.
- **6-Colour Bookmarks &amp; A–B Loop:** Drop colour-coded bookmarks right onto the progress bar, and set green **`A`** and **`B`** loop points (works smoothly even across multi-file chapters).
- **Player Bar:** Previous/Next Chapter, customisable Rewind/Forward skip buttons, Play/Pause (`Space`), per-book Speed (`0.75×–2.5×`), Sleep Timer (`15 / 30 / 45 / 60 min` or **End of Chapter**), Smart Auto-Rewind after pauses, Skip Intro/Outro, Auto-Play Next Book, **Caption Styling** (font, size, text &amp; background colour), and Volume/Mute.
- **Audio Studio (Equalizer):** Click the equalizer icon in the player bar to open the drag-anywhere sound studio with a 10-band equalizer, **Voice Leveler** (evens out quiet and loud parts), **De-Esser** (softens harsh "S" sounds), **Volume Boost (up to +15 dB)**, **Skip Silence**, **Noise Reduction**, **Pitch** control, **L/R Balance**, **Mono**, 7 built-in audiobook presets, and your own saved **Sound Profiles**.

---

## 8. Read-Along eBooks &amp; Automatic Offline Subtitles

- **Built-In eBook Support:** Attach **`.epub`**, **`.djvu`**, or **`.txt`** files from the Details Panel (Tomeva also detects `.epub` and `.djvu` files placed inside a book's folder automatically—no extra eBook software needed).
- **Full-Screen Read-Along Reader:** Switch between **1-Page** and **2-Page Book View**, pick from **6 fonts** and **Dark / Sepia / Light** paper themes, adjust reading sync speed, control playback from the mini player bar, and highlight words or passages directly into your book notes.
- **Automatic Offline Subtitles (`.srt`):** Create synced `.srt` subtitles from your eBook right on your PC—nothing is ever uploaded to the internet. You can save one combined `.srt` file or one file per chapter.
- **Load Multiple `.srt` Files at Once:** Already have separate `.srt` files for each chapter? Click **Load `.srt`** in the Details Panel and select all of them together.

---

## 9. Collections, Multi-Select &amp; Duplicate Finder

### Collections &amp; Multi-Select
- Click `+` next to **Collections** in the sidebar to create a shelf with one of **16 accent colours** (books in a collection display matching coloured borders).
- Click **Select** in the library header to tick multiple books at once—then add them to existing collections, create a new collection, send them to your phone, or batch-edit details.
- Deleting a collection only removes the shelf—your audiobooks stay completely safe.

### Smart Duplicate Finder
Open **Duplicates** in the sidebar (or **Settings → Library → Duplicate Audiobooks**) to review:
- **Extra Folder Files:** Unused lower-quality copies in Archive.org/LibriVox bundles with safe 1-click Recycle Bin cleanup.
- **Duplicate Books Across Folders:** Catches duplicates via ISBN/ASIN, title &amp; author (protecting abridged vs. unabridged and different narrators), chapter layout, and matching runtimes across different file formats.
- **Deep Audio Scan:** Run an optional scan that compares the actual audio to catch identical recordings even when file names and formats don't match.
- Choose **Keep Best Audio** (merges progress, notes, bookmarks, ratings, covers, and collections into one clean entry) or **Merge Tracks** (combines split parts into one book), hide false matches with **Not a Duplicate**, or click **Uncombine** in the Details Panel anytime (an automatic safety backup is saved before every merge).

---

## 10. 6-Language TV Casting, Android Sync &amp; Audiobookshelf

### Cast for TV (Chromecast &amp; Google TV — All 6 Languages)
- Click the **Cast** icon in the player bar to pick any Chromecast or Google TV on your home Wi-Fi.
- Streams DRM-free audiobooks, cover art, chapters, upcoming chapter preview, playback speed, and live `.srt` captions in a clean, dark TV layout—automatically localised into your chosen language (**EN**, **PT**, **ES**, **FR**, **DE**, or **IT**).

### Windows ↔ Android Sync (Home Wi-Fi &amp; USB)
**Tomeva for Android** works completely independently on your phone with local folders and Audiobookshelf—and whenever you also use Tomeva on Windows, open **Device Manager** in the sidebar for effortless home sync:
- **Instant QR Code Pairing (v1.4.1):** Click **Show QR Code** in Device Manager and scan it from **Tomeva for Android → Sync → Scan Desktop QR Code** (zero camera permission needed—uses Google Play Services' built-in scanner). You can also pair using the 6-digit PIN anytime.
- **Automatic IP Reconnection:** If your home router gives your PC a new Wi-Fi address later, your paired phone finds your PC again automatically.
- **Live Phone Storage, "On Phone" Badges &amp; "Select Missing":** Device Manager shows your phone's available storage space, marks books already on your phone with an **On Phone** badge, and lets you click **Select Missing** to pick books you haven't transferred yet.
- **"Continue from PC" Live Handoff:** Start listening on Windows, then tap the **Continue from PC** card on your phone to stream right where you left off in zero seconds—automatically pausing Windows for you.
- **Faster Transfers &amp; 2-Way Alignment:** Background Opus preparation speeds up multi-book transfers for Tomeva Pro users on Android. Per-book **Allow Sync** switches and **Sync Options** checkboxes let you control exactly which books and categories stay synced (progress, bookmarks, ratings, notes, collections, covers, Physical Source Media charms, and Origin Catalog tags).
- **USB &amp; Mounted Folders:** Plug in your phone via USB (or connect wirelessly), or click **Mount Folder** to transfer directly to any SD card or USB drive.

### Self-Hosted Audiobookshelf
- Connect to your own **Audiobookshelf** server under **Settings → Audiobookshelf** to browse libraries, stream, save offline copies, and keep progress in sync (HTTPS is required for remote servers outside your home network).

---

## 11. Settings, Themes, Backups, Waveform Cache &amp; Updates

Click the gear icon in the top-right bar:
- **General:** **Language** (System Default, English, Português, Español, Français, Deutsch, Italiano), **Appearance** (Dark / Light), **Default Audiobook Catalog Source**, skip durations, Smart Auto-Rewind, default speed, Skip Intro/Outro, Auto-Play Next Book, and startup screen toggle.
- **Library:** Library summary, **Open Folder** (`%APPDATA%\tomeva\`), **Export / Restore** library backups, **Soundwave Cache → Export / Import Backup** (so you can move saved waveforms to a new PC without waiting to rebuild them), **Rescan All**, **Duplicate Audiobooks**, and **Reset / Clear Library** (`Clear Library Only` or `Full Reset` behind a 2-step confirmation—never touches your audio files on disk).
- **Audiobookshelf:** Set up or manage your self-hosted Audiobookshelf connection.
- **About:** App version, manual **Check for Updates** (only checks GitHub when you click—never in the background), Supported Formats, helpful links (**Releases**, **Tomeva for Android**, **User Guide**, **Privacy Policy**, **Support on Ko-fi**, **Report Issue** with privacy-safe logs), and **Copy Diagnostics**.
