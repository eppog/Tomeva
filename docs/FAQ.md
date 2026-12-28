# Frequently Asked Questions (FAQ)

## Files, Privacy &amp; Safety

### Does Tomeva modify, rename, or move my audiobook files?
**No — Tomeva is 100% non-destructive.** Every title edit, chapter rename, rating, note, bookmark, collection, and cover override is stored locally in Tomeva's JSON database (`%APPDATA%\tomeva\library.json`). Your original audio files and folder hierarchy on disk are never modified.

The only operations that write or remove files on disk are explicit user actions:
- **Combine Duplicates** merges entries non-destructively in the database by default; it only moves redundant files to the Windows Recycle Bin if you explicitly check that box.
- **Device Transfer** copies or deletes files on the connected USB device or mounted folder you explicitly choose.

### Does Tomeva send any data to cloud servers or require an account?
**No.** There are no accounts, no analytics, no telemetry, and no cloud servers operated by us. All library data stays locally on your PC, and Desktop ↔ Android Wi-Fi sync transfers only across your own local Wi-Fi network. (Optional Android Pro online features such as Online Metadata Lookup, Google Cast SDK loading, user-configured Audiobookshelf servers, or user-initiated bug reports connect only when you trigger them.)

### Where is my library database stored?
On Windows, Tomeva stores its database (`library.json`), cached cover images (`covers/`), and automatic safety backups in:
```text
%APPDATA%\tomeva\
```
You can open this folder in one click via **Settings → Library → Open Folder**.

---

## Folder Organization &amp; Scanning

### Does each audiobook need its own folder before importing?
**No — it is not enforced.**
- **Single-file audiobooks (`.m4b`, `.opus`, `.aax`, single `.mp3`):** Work cleanly side-by-side in a flat `Audiobooks/` or `Audiobooks/Author/` folder.
- **Multi-file chapter audiobooks (`.mp3`, `.wav`, `.flac`, `.ogg`):** **We strongly recommend giving each multi-file audiobook its own subfolder** (for example, `Audiobooks/Frank Herbert/Dune/01.mp3`, `02.mp3`, …). This prevents chapters from different books from mixing together and ensures companion `cover.jpg` files attach to the right book.

### Why is Rescan so fast?
Tomeva uses an **incremental scanner**. If a folder's audio files still have the same file names, sizes, and modified timestamps, Tomeva skips heavy audio re-parsing and finishes in milliseconds.

---

## Audio Formats &amp; DRM

### Which audiobook formats are supported?
Tomeva scans and plays **`.m4b`, `.m4a`, `.mp4`, `.aac`, `.mp3`, `.opus`, `.ogg`, `.oga`, `.webm`, `.mka`, `.flac`, and `.wav`** natively, including multi-file chapter folders and multi-part `.m4b` books. Tomeva also imports missing metadata and chapters automatically from sidecar Audiobookshelf **`metadata.json`** files without modifying your audio files.

### Why can't I play `.aax`, `.aaxc`, or `.aa` Audible files directly?
Audible `.aax`, `.aaxc`, and legacy `.aa` files (and Apple FairPlay `.m4b` files) are encrypted with DRM. Tomeva detects them and displays their **DRM status** (and metadata/chapters where readable) in your library, but cannot play encrypted audio streams directly.

---

## Duplicates &amp; Collections

### How does duplicate detection work, and could it mess up my collections?
Tomeva spots duplicates using three signals:
1. Matching **ASIN or ISBN**
2. Matching **normalized Title &amp; Author** — protected by a **±15% runtime check** (so Abridged and Unabridged editions aren't falsely merged) and a **narrator check** (so different narrators / full-cast productions stay separate)
3. **Identical file size &amp; duration** (within ±2 seconds)

Combining duplicates is completely safe for your collections:
- Every collection containing *either* copy automatically keeps the unified entry.
- Metadata, cover art, progress, notes, bookmarks, ratings, and favorites merge into the single entry.
- An automatic `library.pre-combine-*.json` backup is saved beforehand, and you can click **Uncombine** in the book's Right Inspector anytime to restore separate entries.

### Can I add multiple books to an existing collection at once?
Yes! Click **Select** in the library header, check the books you want, and either pick a shelf from the quick dropdown or click **`+ New Collection`** — the dialog includes an **Add to Existing** tab where you can check multiple collections at once (or switch to **Create Collection**).

---

## Installation, Languages &amp; Migration

### What is the difference between `Tomeva-Setup` and `Tomeva-Portable`?
- **`Tomeva-Setup-1.2.1.exe`** — Standard Windows installer with custom install path, Start Menu &amp; Desktop shortcuts, and a clean entry in Windows Apps &amp; Features.
- **`Tomeva-Portable-1.2.1.exe`** — Standalone portable executable you can run from any folder or USB drive without installing.

Both use `%APPDATA%\tomeva\` for your library database.

### Why does Windows SmartScreen warn when I open the `.exe`?
Tomeva is an independent app distributed without a paid Microsoft EV code-signing certificate, so Windows Defender SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** to proceed safely.

### How do I change the interface language?
Open **Settings → General → Language** and choose **System Default** or any of the 6 bundled languages (**English**, **Português**, **Español**, **Français**, **Deutsch**, **Italiano**). Changes take effect immediately without restarting.

### How do I move my Tomeva library to another PC?
1. On your first PC, open **Settings → Library → Export** to save a JSON backup.
2. Copy your audiobook folders to the second PC, install Tomeva, and click **Settings → Library → Restore** to load the backup. A pre-restore safety backup is created automatically.

### How do I clear or reset Tomeva cleanly without deleting my audiobooks?
Open **Settings → Library → Reset / Clear Library** and choose **Clear Library Only** (removes folders, books, collections, and cached covers while keeping settings and paired devices) or **Full Reset** (also resets settings, theme, language, and paired devices). A two-step **Danger** confirmation prompt appears first, reminding you to back up via **Settings → Library → Export**. Your audiobook folders and files on disk are **never** touched.
