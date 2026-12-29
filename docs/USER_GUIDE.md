# Tomeva User Guide &amp; How-Tos

A complete guide to organizing, listening, and syncing your local audiobook library with **Tomeva**.

## Table of Contents
1. [Adding &amp; Organizing Your Library](#1-adding--organizing-your-library)
2. [Recommended Folder Layout](#2-recommended-folder-layout)
3. [Browsing, Searching &amp; Filtering](#3-browsing-searching--filtering)
4. [Center-Stage Book View &amp; Right Inspector](#4-center-stage-book-view--right-inspector)
5. [Editing Book Details &amp; Chapters](#5-editing-book-details--chapters)
6. [Collections &amp; Multi-Select](#6-collections--multi-select)
7. [Combining &amp; Uncombining Duplicates](#7-combining--uncombining-duplicates)
8. [Playback, SeekBar &amp; Sleep Timer](#8-playback-seekbar--sleep-timer)
9. [Android Companion Sync &amp; USB Device Manager](#9-android-companion-sync--usb-device-manager)
10. [Settings, Themes, Languages &amp; Backups](#10-settings-themes-languages--backups)

---

## 1. Adding &amp; Organizing Your Library

1. Click **+ Import → Add Folder** in the top bar (or click `+` next to **Folders** in the left sidebar) to watch an audiobook root folder.
2. Or click **+ Import → Import Files** to import individual files. Selecting multiple chapter files at once automatically groups them into a single audiobook entry.
3. Tomeva automatically groups chapters into **one entry per audiobook**:
   - Single-file containers (`Book.m4b`, `Book.mp4`, `Book.aac`, `Book.opus`, `Book.webm`, `Book.mka`, `Book.aax`, `Book.aa`, `Book.mp3`) appear as one book with embedded chapters.
   - Multi-file folders (`Author/Book/01.mp3`, `02.mp3`, …) and multi-disc folders (`CD1/`, `Disc 1/`) collapse into one book with ordered chapters.
   - Multi-part `.m4b` files (`Part 1.m4b`, `Part 2.m4b`) with matching album tags combine their embedded chapters into one book.
   - Sidecar Audiobookshelf **`metadata.json`** files automatically fill missing title, author, narrator, series, year, publisher, ISBN/ASIN, genres, description, and chapters without overwriting existing tags.
4. Click the **Rescan** icon in the top bar anytime you add or remove files on disk.
   - Rescans are **incremental**: unchanged folders skip audio re-parsing and finish in milliseconds.
   - Rescans are **non-destructive**: they never overwrite your personal edits, ratings, notes, bookmarks, collections, covers, or playback progress.

---

## 2. Recommended Folder Layout

Tomeva **does not** force you to rename or move files on disk:

- **Single-file audiobooks (`.m4b`, `.opus`, `.aax`):** Work cleanly anywhere — including flat `Audiobooks/` or `Audiobooks/Author/` folders.
- **Multi-file chapter audiobooks (`.mp3`, `.wav`, `.flac`, `.ogg`):** **Recommended:** give each multi-file audiobook its own folder so chapters from two different books never mix together and companion cover images (`cover.jpg`, `folder.jpg`) auto-attach to the right book:

```text
Audiobooks/
├── Dune.m4b
└── Brandon Sanderson/
    └── The Way of Kings/
        ├── cover.jpg
        ├── 01 - Prelude.mp3
        └── 02 - Prologue.mp3
```

---

## 3. Browsing, Searching &amp; Filtering

- **Instant Search:** Type in the top bar to match across titles, subtitles, authors, narrators, series, publishers, genres, formats, ISBN, and ASIN.
- **Sidebar Filters:** Jump between **All Audiobooks**, **Continue Listening**, **Missing Info**, **DRM Protected**, **Favorites**, **Finished**, custom **Collections**, and individual **Folders**.
- **Library Header Controls:**
  - **Format Filter:** Filter to `M4B`, `MP3`, `OPUS`, `AAX`, etc.
  - **Sort:** Title, Author, Reader, Rating, Length, Recently Played, or Recently Added.
  - **Grid / Table View:** Toggle between cover art cards and a dense sortable table.
- **Resizable Layout:** Drag the vertical divider between the sidebar and library (or between the book view and right inspector) to customize widths; double-click any divider to reset to default.

---

## 4. Center-Stage Book View &amp; Right Inspector

Click any audiobook card or row to open it in the **Center-Stage View**:

- **Top Bar:** Gold back chevron (`‹`, or press `Esc`), **Collections** icon (automatically tinted to match the collection's color), **Favorite** heart, **Finished** checkmark, and **`⋯`** to open the inline **Metadata &amp; Chapters** editor.
- **Hero Stage:** Large centered uncropped cover (hover to click **Change Cover**), title, author/reader/series, progress bar with quick **Reset**, and a primary **Start / Resume Listening** button.
- **Chapters List:** Highlights the currently playing chapter with a **Play** icon, labels **Starts** and **Duration** clearly, nests chapters under **Book / Part** headers, and displays section badges (`Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`). Click any chapter to jump playback directly to that timestamp.

### Collapsible Hover-Reveal Right Inspector
Hover over the right pane to reveal the collapse chevron (`›`) on the left and close button (`×`) on the right. When hidden, a compact vertical **INSPECTOR** rail lets you restore it anytime. Each section collapses independently:
- **Overview:** Synopsis, personal 5-star rating, technical details (format, bitrate, sample rate, channels, size, DRM status, ASIN/ISBN), unique color-coded genre pills, and expandable track/file-path list.
- **Notes:** Dedicated **Characters**, **Locations**, and **General Notes** text areas that auto-save non-destructively when you leave a field.
- **Bookmarks:** Add timestamped notes at your current listening position and click any bookmark to jump straight back.
- **Transfer &amp; File:** **Send to `<Connected Device>`** (when paired, or **Send to Android** when unpaired), Show in Explorer, **Uncombine** (shown on merged entries), or Remove from Library (removes from Tomeva's database only — never deletes your files).

---

## 5. Editing Book Details &amp; Chapters

Click **`⋯`** on any book (or on any card/row in the library) to open the **Inline Center-Stage Editor** (`Metadata` and `Edit &amp; Build Chapters` tabs):
- **Metadata:** Edit **Title, Subtitle, Author, Reader, Series, Book #, Publisher, Release Year, Language, Genres, ISBN, ASIN**, and **Synopsis**, or click **Change Cover** to pick any `.jpg`, `.png`, or `.webp` image from your computer.
- **Edit &amp; Build Chapters:** Add or refine chapters non-destructively using **Add From–To**, inline **`+ Above` / `+ Below`** buttons, **Book / Part** grouping and section role selectors (`Intro`, `Prologue`, `Epilogue`, `Citation`, `Outro`, etc.), **Upload / Paste Text** (`.txt`, `.cue`, `.json`, `.csv`, `.tsv`), **Shift / Split**, an interactive audio scrub timeline, and **Export `.txt` / `.cue`**.
- Click **`Save Changes` / `Save Chapters`** to persist locally without modifying your audio files, or use the top-left `‹` arrow / `Cancel` / `×` to return to the book view.

---

## 6. Collections &amp; Multi-Select

- **Create a collection:** Click `+` next to **Collections** in the sidebar, choose a name, optional description, one of 16 unique accent colors (books inside a collection display matching colored card outlines), and optionally tick audiobooks to include.
- **Add single book:** Open a book and click the **Collections** icon next to Favorites to check/uncheck shelves.
- **Add multiple books at once:** Click **Select** in the library header, check the audiobooks you want, and click **`+ New Collection`** (or use the quick dropdown). When books are selected, the modal lets you either **Add to Existing** (checking one or more existing collections) or **Create Collection**.
- Deleting a collection only removes the shelf — your audiobooks stay untouched in your library and on disk.

---

## 7. Combining &amp; Uncombining Duplicates

Whenever Tomeva detects duplicate copies (matching ASIN/ISBN, normalized Title + Author with ±15% runtime and narrator safeguards, or identical file size &amp; duration), **Duplicates** appears in the sidebar (and under **Settings → Library → Duplicate Audiobooks**):

1. Review each detected group and confirm which copy is marked **Primary** (Tomeva automatically recommends the best playable copy based on DRM-free status, playback progress, notes/bookmarks, format, and metadata completeness).
2. Choose the combine mode per group:
   - **Keep Best Audio (default):** Combines all metadata, cover art, furthest progress, notes, bookmarks, ratings, and collections into **one unified entry** using the primary audio file, and remembers the merged path so future rescans won't recreate the duplicate.
   - **Merge Tracks:** For split multi-part files that scanned as separate books (e.g., Part 1 + Part 2), joins all audio tracks and chapters sequentially into one continuous multi-part audiobook.
3. Uncheck **Combine** on any edition you intentionally want to keep separate.
4. *(Optional)* In **Keep Best Audio** mode, you can tick **Also move redundant audio files to Recycle Bin** to reclaim disk space safely. Leave it unchecked to keep all files untouched on disk.
5. **Uncombine anytime:** Open any combined book's **Right Inspector → Transfer &amp; File → Uncombine** to restore the separate entries immediately. Tomeva also writes an automatic `library.pre-combine-*.json` backup before combining.

---

## 8. Playback, SeekBar &amp; Sleep Timer

- **Enhanced SeekBar:**
  - Hover anywhere along the bar to preview the exact timestamp and chapter title.
  - Toggle **Book / Chapter** on the left to zoom the bar into just the current chapter.
  - Click the right-side timestamp to switch between **Remaining Time** and **Total Duration**.
- **Controls:** Previous/Next Chapter, customizable Rewind/Forward skip buttons, Play/Pause (`Space`), Quick Bookmark, Playback Speed (`0.75x–2.5x`), Sleep Timer (`15 / 30 / 45 / 60 min` or **End of Chapter**), and Volume/Mute.

---

## 9. Android Companion Sync &amp; USB Device Manager

Open **Device Manager** in the sidebar:

### Wi-Fi Sync (Recommended for Android)
- The local Wi-Fi Sync server starts automatically when Tomeva opens and advertises itself over your local LAN via mDNS.
- Open **Tomeva for Android → Sync** on your phone (on the same Wi-Fi network) to auto-discover this PC and pair using the persistent **6-digit Pairing PIN**.
- Paired phones appear under **Saved Paired Android Devices** with live **Tomeva Running / App Not Detected** status and a **Sync Now** button to trigger a manual 2-way Wi-Fi sync right from your PC.
- Expand **Sync Options** to choose exactly which categories sync between your PC and phone (playback progress &amp; status, bookmarks/favorites/ratings, collections, basic metadata &amp; chapters, and cover art — plus **Book Notes**, extended metadata, and listening statistics when connected to **Tomeva Pro for Android**). Unchecked items are never synced or overwritten in either direction.

### USB (ADB / MTP) &amp; Mounted Folders
- Plug in your Android phone via USB (set to **File Transfer** or **USB Debugging**) or connect via Android Wireless Debugging and click **Scan Devices**, or click **Mount Folder** to target any SD card, flash drive, or sync folder.
- **Left Pane:** Browse audiobooks already on the device, remove items to free space, or pull newer playback progress back to your PC.
- **Right Pane:** Select books from your PC library (or click **Select Missing** to grab only books not yet on the device) and click **Transfer** with optional cover art and `audiobook-meta.json` manifests.

---

## 10. Settings, Themes, Languages &amp; Backups

Click the gear icon in the top-right bar:
- **General:** Switch **Language** (System Default, English, Português, Español, Français, Deutsch, Italiano), **Appearance** (Dark / Light), skip back/forward durations, default playback speed, and startup splash screen toggle.
- **Library:** View library stats &amp; database path, **Open Folder** (`%APPDATA%\tomeva\`), **Export / Restore** JSON backups, **Rescan All**, check **Duplicate Audiobooks**, or **Reset / Clear Library** (`Clear Library Only` vs. `Full Reset` behind a two-step **Danger** confirmation prompt; never touches user audio files on disk).
- **About:** View app version, platform, Supported Formats, quick links (**Releases**, **Tomeva for Android**, **User Guide**, **Privacy Policy**, **Report Issue** with pre-filled diagnostics & `.log` export), **Copy Diagnostics**, and credits (**Created by eppog**).
