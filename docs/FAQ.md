# Frequently Asked Questions (FAQ)

## Files, Privacy &amp; Safety

### Does Tomeva modify, rename, or move my audiobook files?
**No — Tomeva is 100% non-destructive by default.** Every title edit, chapter rename, rating, note, bookmark, collection, physical media badge, origin source, and cover override is stored locally in Tomeva's JSON database (`%APPDATA%\tomeva\library.json`). Your original audio files and folder hierarchy on disk are never touched during scanning or editing.

The only operations that write or remove files on disk are explicit user actions:
- **Convert, Embed &amp; Export Studio** writes new `.opus`, `.m4b`, or embedded copies to your chosen destination (with optional Windows Recycle Bin cleanup if you check that box).
- **Combine Duplicates** merges entries non-destructively in the database by default; it only moves redundant files to the Windows Recycle Bin if you explicitly enable that option.
- **Redundant Folder Files Cleanup** (e.g., extra MP3 copies alongside M4B files in Archive.org/LibriVox bundles) only moves the unused lower-quality audio files to the Windows Recycle Bin when you explicitly click the cleanup button and confirm.
- **Device Transfer** copies or deletes files on the connected USB device or mounted folder you explicitly choose.

### Does Tomeva send any data to cloud servers, require an account, or phone home?
**No.** There are no accounts, no analytics, no telemetry, no silent background update checks, and no cloud servers operated by us. All library data stays locally on your PC, and Desktop ↔ Android Wi-Fi sync transfers only across your own local Wi-Fi network. Optional network actions (15-source Online Metadata Lookup, Google Cast, user-configured Audiobookshelf servers, Whisper model downloads, manual **Check for Updates**, or user-initiated bug reports) connect **only** when you trigger them.

### Is Tomeva for Windows completely free?
**Yes.** Tomeva for Windows is 100% free with every desktop feature unlocked — no subscriptions, paywalls, or ads. Optional one-time tips via Ko-fi are appreciated but never required.

### Where are my library database and cached soundwaves stored?
On Windows, Tomeva stores its database (`library.json`), cached covers (`covers/`), cached Soundwave peak indexes (`waveforms/`), and automatic safety backups in:
```text
%APPDATA%\tomeva\
```
Open this folder in one click via **Settings → Library → Open Folder**.

---

## Folder Organization &amp; Scanning

### Can I add multiple audiobook folders across different drives? What if I add a parent folder later?
**Yes!** You can watch as many root folders across as many drives as you like. To prevent duplicate scans, Tomeva automatically guards against nested folders:
- If you try to add a subfolder already covered by an existing root, Tomeva lets you know it's already watched.
- If you add a **parent folder** that contains one or more existing watched subfolders, Tomeva automatically **consolidates** those nested roots into the parent folder cleanly without losing any edits, progress, notes, or bookmarks.

### Does each audiobook need its own folder before importing?
**No — it is not enforced.**
- **Single-file audiobooks (`.m4b`, `.opus`, `.aax`, single `.mp3`):** Work cleanly side-by-side in a flat `Audiobooks/` or `Audiobooks/Author/` folder.
- **Multi-file chapter audiobooks (`.mp3`, `.wav`, `.flac`, `.ogg`):** **We strongly recommend giving each multi-file audiobook its own subfolder** (for example, `Audiobooks/Frank Herbert/Dune/01.mp3`, `02.mp3`, …). This prevents chapters from different books from mixing together and ensures companion `cover.jpg` files attach to the right book.

### Why did my LibriVox / Archive.org download show redundant MP3 files alongside M4B?
Many Archive.org and LibriVox bundles include the exact same recording in multiple qualities (e.g., `.m4b` plus 64 kbps and 128 kbps `.mp3` or `.ogg` sets). Tomeva automatically detects these multi-quality bundles, selects the best format (`.m4b`), filters out Archive.org spectrogram PNGs from cover selection, reads the offline `*_meta.xml` sidecar for rich metadata, and displays a warm amber **Redundant Folder Files** banner in Center Stage (and in **Duplicates**) so you can review and safely move the unused copies to the Windows Recycle Bin in one click.

### Why is Rescan so fast?
Tomeva uses an **incremental scanner**. If a folder's audio files still have the same names, sizes, and modified timestamps, Tomeva skips heavy audio re-parsing and finishes in milliseconds — while still self-healing any stale or out-of-bounds chapters automatically.

---

## Audio Formats, DRM &amp; Read-Along

### Which audio, eBook, and subtitle formats are supported?
- **Audio (Native Playback):** `.m4b`, `.m4a`, `.mp4`, `.aac`, `.mp3`, `.opus`, `.ogg`, `.oga`, `.webm`, `.mka`, `.flac`, and `.wav` (including multi-file chapter folders and multi-part `.m4b` chapter-range splits like `01-16` / `17-31`).
- **Audio (DRM Inspection):** `.aax`, `.aaxc`, `.aa` (Audible), FairPlay, and CENC.
- **Sidecar Metadata &amp; Chapters:** Audiobookshelf `metadata.json`, Archive.org/LibriVox `*_meta.xml`, `.cue`, `.txt`, `openbook.json`, and Libby tracklists.
- **Read-Along &amp; Timed Captions:** `.epub`, **`.djvu`** (pure-TypeScript DjVu v3 decoder with `NAVM` bookmarks and Archive.org `*_djvu.xml` / `*_djvu.txt`), `.txt`, and `.srt` (including multi-file `.srt` import).

### Why can't I play `.aax`, `.aaxc`, or `.aa` Audible files directly?
Audible `.aax`, `.aaxc`, and legacy `.aa` files (and Apple FairPlay `.m4b` files) are encrypted with DRM. Tomeva inspects them and displays their **DRM status** (and readable metadata/chapters) in your library, but cannot play encrypted audio streams directly.

### How does Offline Whisper `.srt` generation work? Does it upload my audio?
**No — it runs 100% locally on your CPU.** Tomeva aligns local speech timestamps from `whisper.cpp` (`v1.9.6`) onto clean text from an attached `.epub`, `.djvu`, or `.txt` file to generate accurate per-chapter or combined `.srt` subtitle files. You can also load multiple existing `.srt` files at once from the Right Inspector.

### What if a book has no cover art?
Tomeva renders a rich, deterministic **cloth-bound placeholder cover** (styled with the book's title and author in warm literary colors) across Library Grid/List, Center Stage, the Player Bar, and Modals — and you can replace it anytime via **Change Cover** or **15-Source Online Lookup**.

---

## Metadata, Chapters, Duplicates &amp; Collections

### How do I clean up messy double-numbered chapters like `01 - I. The Atlantic States`?
Open **`⋯` → Edit &amp; Build Chapters → Rename** to use **Template Mode**:
- Pick a 1-click starter pill (`Chapter 1: Title`, `Title Only`, `I. Title`, `01. Title`, `Chapter One: Title`, or `Numbers Only`) or build your own pattern using `{n}`, `{0n}`, `{roman}`, `{word}`, `{title}`, and `{raw}`.
- Tomeva automatically strips stacked duplicate numbers (`01 - I.`, `08 - VIII.`, `01 - Prologue`) before applying your pattern, previews the result live, and can skip special sections (`Prologue`, `Intro`, `Credits`).

### What are the Physical Media and `+ Source` charms on a book?
- **Physical Media charm (`+ Media`):** Tag where the recording originally came from (`CD`, `MP3 CD`, `Cassette`, `Vinyl`, `Reel-to-Reel`, `Playaway`, `Radio`, or `Digital`) with a matching icon badge.
- **Audiobook Source charm (`+ Source`):** Pin the preferred catalog for that book (`Audible`, `LibriVox`, `Archive.org`, `Apple Books`, `Storytel`, etc.) with optional **Fetch &amp; apply metadata on select** and 1-click **Re-fetch**. You can also set a library-wide default catalog in **Settings → General**.

### How does duplicate detection work, and could it mess up my collections?
Tomeva spots duplicates across formats and folders using multiple safeguards:
1. Matching **ASIN or ISBN**
2. Matching **normalized Title &amp; Author** — protected by a **±15% runtime check** and **narrator check** so Abridged/Unabridged or different narrators aren't falsely merged
3. **Chapter Structure Fingerprinting** &amp; **Exact-Runtime Cross-Format Match**
4. **Multi-Part / Split-Disc** detection &amp; **Identical File** checks
5. Optional on-demand **Deep Audio Scan** (audio-payload SHA-256 hash + FFmpeg speech-cadence acoustic fingerprinting)

Combining duplicates is completely safe for your collections:
- Every collection containing *either* copy keeps the unified entry, and metadata, cover art, furthest progress, notes, bookmarks, ratings, and favorites merge cleanly.
- An automatic `library.pre-combine-*.json` backup is saved beforehand, and you can click **Uncombine** in the Right Inspector anytime.

### Can I add multiple books to an existing collection at once?
Yes! Click **Select** in the library header, check the books you want, and either pick a shelf from the quick dropdown or click **`+ New Collection`** — the dialog lets you check multiple existing collections under **Add to Existing** or create a new shelf.

---

## Installation, Updates, Languages &amp; Migration

### What is the difference between `Tomeva-Setup` and `Tomeva-Portable`?
- **`Tomeva-Setup-1.4.0.exe`** — Standard Windows installer with custom install path, Start Menu &amp; Desktop shortcuts, bundled offline Whisper `v1.9.6` runtime, and a clean uninstaller.
- **`Tomeva-Portable-1.4.0.exe`** — Standalone portable executable you can run from any folder or USB drive without installing (downloads the Whisper runtime on demand in-app if you use `.srt` generation).

Both store your library in `%APPDATA%\tomeva\`.

### Why does Windows SmartScreen warn when I open the `.exe`?
Tomeva is an independent freeware app distributed without a paid Microsoft EV code-signing certificate, so Windows Defender SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** to proceed safely (SHA-256 checksums are published on every GitHub release).

### How do I check for updates?
Tomeva never checks for updates automatically in the background. Whenever you want to check, open **Settings → About → Check for Updates** to compare your version against the latest GitHub release and jump straight to the download page if a newer build is out.

### How do I change the interface language?
Open **Settings → General → Language** and choose **System Default** or any of the 6 bundled languages (**English**, **Português**, **Español**, **Français**, **Deutsch**, **Italiano**). Changes take effect immediately without restarting.

### How do I move my Tomeva library and Soundwave cache to another PC?
1. On your first PC, open **Settings → Library → Export** to save a JSON library backup.
2. *(Optional, saves re-indexing time)* Open **Settings → Library → Soundwave Cache → Export Backup** to save a `.tomeva-wavecache` archive of all your pre-computed waveforms.
3. Copy your audiobook folders to the second PC, install Tomeva, click **Settings → Library → Restore** to load your library backup, and use **Soundwave Cache → Import Backup** to restore your waveforms with integrity verification.

### How do I clear or reset Tomeva cleanly without deleting my audiobooks?
Open **Settings → Library → Reset / Clear Library** and choose **Clear Library Only** (removes folders, books, collections, and cached covers while keeping settings and paired devices) or **Full Reset** (also resets settings, theme, language, and paired devices). A two-step **Danger** confirmation prompt appears first. Your audiobook folders and files on disk are **never** touched.
