# Frequently Asked Questions (FAQ)

## Files, Privacy &amp; Safety

### Does Tomeva rename, move, or change my audiobook files?
**No.** Every title edit, chapter rename, rating, note, bookmark, collection, physical media tag, origin catalog, and cover change is saved separately in Tomeva's local library file (`%APPDATA%\tomeva\library.json`). Your original audio files and folders stay completely untouched during scanning and editing.

Files are only written or removed when you explicitly ask for it:
- **Convert, Embed &amp; Export** writes fresh `.opus`, `.m4b`, or embedded copies to the folder you choose (and only sends old files to the Recycle Bin if you tick that option).
- **Combine Duplicates** merges entries inside Tomeva without touching disk files by default; it only moves extra copies to your Windows Recycle Bin if you explicitly tick that box.
- **Extra Folder Files Cleanup** (for Archive.org/LibriVox bundles with extra MP3 copies) only moves the unused copies to your Recycle Bin after you click and confirm.
- **Device Transfer** copies or removes files only on the phone, SD card, or folder you select.

### Does Tomeva upload anything to the cloud, require an account, or track me?
**No.** There are no accounts, no ads, no tracking, no background update checks, and no cloud servers run by us. Everything stays on your computer, and PC ↔ Android Wi-Fi sync or streaming goes directly over your home Wi-Fi. Optional online features (15-source book info lookup, TV casting, your own Audiobookshelf server, subtitle model downloads, manual **Check for Updates**, or bug reports) only connect to the internet when you click them.

### Is Tomeva for Windows completely free? What about Tomeva for Android?
- **Tomeva for Windows** is **100% free** with every desktop feature unlocked—no subscriptions, paywalls, or ads. Optional one-time tips on Ko-fi are welcome if you'd like to support development.
- **Tomeva for Android** works completely independently on your phone with a generous **Free** tier (local library, playback, chapters, bookmarks, up to 3 collections, Android Auto, manual Wi-Fi &amp; USB sync, QR pairing, Continue from PC streaming, Smart Offload, themes &amp; 6 languages) plus an optional one-time **Tomeva Pro** unlock via Google Play—never a subscription.

### Does QR Code pairing on Android need Camera permission?
**No.** Tomeva for Android uses Google Play Services' built-in system scanner, so Tomeva never asks for or holds Camera permission. Google Play Services reads the QR code locally and hands only the home Wi-Fi pairing info to Tomeva.

### Where does Tomeva store my library and saved waveforms?
On Windows, Tomeva saves your library (`library.json`), cached covers (`covers/`), saved audio waveforms (`waveforms/`), and automatic safety backups in:
```text
%APPDATA%\tomeva\
```
Open it in one click from **Settings → Library → Open Folder**.

---

## Folders &amp; Scanning

### Can I add multiple audiobook folders across different drives?
**Yes!** Watch as many folders across as many drives as you like. Tomeva prevents double-scanning automatically:
- If you try to add a subfolder already inside a watched folder, Tomeva lets you know it's already covered.
- If you add a **parent folder** containing folders you already added earlier, Tomeva automatically merges them into the parent folder cleanly without losing any edits, notes, bookmarks, or progress.

### Does every audiobook need its own folder?
**No.**
- **Single-file audiobooks (`.m4b`, `.m4a`, `.opus`, `.aax`, single `.mp3`):** Work fine sitting side-by-side in one `Audiobooks/` or `Audiobooks/Author/` folder.
- **Multi-file chapter audiobooks (`.mp3`, `.m4a`, `.wav`, `.flac`, `.ogg`):** Putting each multi-file book in its own subfolder (e.g. `Audiobooks/Frank Herbert/Dune/01.mp3`, `02.mp3`, …) keeps chapters from two books from mixing together and ensures companion covers or eBooks attach to the right book.

### Why did my LibriVox / Archive.org download show extra MP3 files next to an M4B?
Many Archive.org and LibriVox downloads include the same book in several qualities (like `.m4b` plus 64 kbps and 128 kbps `.mp3` copies). Tomeva automatically picks the best version (`.m4b`), skips audio-graph images when choosing a cover, reads the included info file, and shows a banner so you can review and safely send the unused extra files to your Recycle Bin in one click.

### Why is Rescan so fast?
Tomeva remembers which files haven't changed since the last scan and skips re-reading them—finishing in moments while automatically repairing any broken chapter lists.

---

## Audio Formats, Merging, Locked Files &amp; Read-Along

### Which audiobook, eBook, and subtitle formats work?
- **Audio (Plays Directly):** `.m4b`, `.m4a`, `.mp4`, `.aac`, `.mp3`, `.opus`, `.ogg`, `.oga`, `.webm`, `.mka`, `.flac`, and `.wav` (including multi-file folders and multi-part `.m4b` books).
- **Audio (Detected as Locked):** Audible `.aax`, `.aaxc`, `.aa`, and Apple FairPlay files.
- **Tracklists &amp; Info Files:** Audiobookshelf `metadata.json`, Archive.org/LibriVox `*_meta.xml`, `.cue`, `.txt`, `openbook.json`, and Libby tracklists.
- **Read-Along &amp; Captions:** `.epub`, `.djvu`, `.txt`, and `.srt` (including loading multiple `.srt` files at once).

### Can Tomeva merge a folder of MP3 or M4A tracks into one chapterized M4B or Opus file?
**Yes!** Open **Details Panel → Transfer &amp; File → Convert, Embed &amp; Export**:
- Pick **M4B (`.m4b`)** to combine all tracks into one single chapterized `.m4b` audiobook with cover art and book details embedded—even when tracks have different bitrates, sample rates, or mixed formats like `.mp3` and `.m4a`.
- Pick **Opus (`.opus`)** and tick **Merge into a single chapterized `.opus` file** to create one compact, chapterized `.opus` audiobook with embedded cover art.
Your original files always stay untouched unless you explicitly tick the Recycle Bin option.

### Why can't I play `.aax`, `.aaxc`, or `.aa` Audible files?
Audible `.aax`, `.aaxc`, and `.aa` files (and Apple FairPlay `.m4b` files) are copy-protected (DRM). Tomeva shows their lock status and readable details/chapters in your library, but cannot play encrypted audio streams.

### How does automatic subtitle generation work? Does it upload my audio?
**No—it runs 100% offline on your PC.** Tomeva listens locally on your computer and matches the spoken audio to the clean text from your `.epub`, `.djvu`, or `.txt` eBook to create synced `.srt` captions. You can also load existing `.srt` files (including many chapter `.srt` files at once) from the Details Panel.

### What if a book doesn't have cover art?
Tomeva automatically creates a classic woven book-cloth cover with the book's title and author—and you can swap it anytime with **Change Cover** or **Search Online**.

---

## Editing, Chapters, Duplicates &amp; Collections

### How do I fix messy double-numbered chapters like `01 - I. The Beginning`?
Open **`⋯` → Edit &amp; Build Chapters → Rename** to use **Template Mode**:
- Pick a one-click style (`Chapter 1: Title`, `Title Only`, `I. Title`, `01. Title`, `Chapter One: Title`, or `Numbers Only`) or type your own pattern.
- Tomeva automatically removes doubled numbers (`01 - I.`, `08 - VIII.`, `01 - Prologue`), previews the new names live before you apply them, and can skip special sections like `Prologue`, `Intro`, and `Credits`.

### What are the Physical Source Media and Origin Catalog badges on a book?
- **Physical Source Media (`+ Media`):** Tag where the recording originally came from (`Audio CD`, `MP3 CD`, `Cassette Tape`, `Vinyl LP`, `Reel-to-Reel`, `Playaway`, `Radio / Broadcast`, or `Digital Release`).
- **Origin Catalog (`+ Source`):** Pin your preferred online catalog for that book (`Audible`, `LibriVox`, `Archive.org`, `Apple Books`, `Storytel`, etc.), with an option to fetch &amp; apply details automatically or re-fetch in one click. You can also pick a library-wide default under **Settings → General**. Both badges sync two-way with Tomeva for Android.

### How does duplicate detection work, and is it safe for my collections?
Tomeva finds duplicates via ISBN/ASIN, title &amp; author (protecting abridged vs. unabridged editions and different narrators), chapter layout, matching runtimes across formats, and an optional **Deep Audio Scan** that compares the actual audio.

Combining duplicates is completely safe:
- Every collection holding *either* copy keeps the combined book, and your furthest progress, notes, bookmarks, ratings, favorites, and cover merge cleanly.
- Tomeva saves an automatic safety backup before merging, and you can click **Uncombine** in the Details Panel anytime.

### Can I add several books to a collection at once?
Yes! Click **Select** in the library header, tick the books you want, and either pick a shelf from the quick dropdown or click **`+ New Collection`** to check multiple existing collections (or create a new one).

---

## Installation, Updates, Languages &amp; Moving PCs

### What is the difference between `Tomeva-Setup` and `Tomeva-Portable`?
- **`Tomeva-Setup-1.4.1.exe`** — Standard Windows installer with Start Menu &amp; Desktop shortcuts, clean uninstaller, and the offline subtitle engine built in.
- **`Tomeva-Portable-1.4.1.exe`** — Run straight from any folder or USB drive with no installation (downloads the offline subtitle engine only if you use it).

Both keep your library in `%APPDATA%\tomeva\`.

### Why does Windows SmartScreen warn when I open the `.exe`?
Tomeva is independent freeware without a paid code-signing certificate, so Windows Defender SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** to continue (SHA-256 checksums are published on every GitHub release).

### How do I check for updates?
Tomeva never checks for updates in the background. Anytime you'd like to check, open **Settings → About → Check for Updates** to see if a newer release is available on GitHub.

### How do I change the language?
Open **Settings → General → Language** and choose **System Default** or any of the 6 built-in languages (**English**, **Português**, **Español**, **Français**, **Deutsch**, **Italiano**). It switches immediately without restarting—and Cast for TV automatically follows your language too.

### How do I move my library and waveforms to a new PC?
1. On your old PC, go to **Settings → Library → Export** to save a library backup file.
2. *(Optional, saves time)* Go to **Settings → Library → Soundwave Cache → Export Backup** to save your pre-built waveforms.
3. Copy your audiobook folders to the new PC, install Tomeva, use **Settings → Library → Restore** to load your library, and **Soundwave Cache → Import Backup** to restore your waveforms.

### How do I reset Tomeva without deleting my audiobooks?
Go to **Settings → Library → Reset / Clear Library** and pick **Clear Library Only** (clears books, folders, collections, and cached covers while keeping settings and paired phones) or **Full Reset** (resets everything in Tomeva). A 2-step confirmation appears first, and your audiobook files on disk are **never** touched.
