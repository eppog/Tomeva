# Tomeva Troubleshooting Guide

Use this guide to resolve common scanning, metadata, Soundwave, Read-Along, playback, Chromecast, Android sync, and Windows installation issues.

---

## 1. Library, Scanning &amp; Multi-Quality Folders

### Multiple chapters appeared as separate audiobooks
- **Cause:** Loose `.mp3` / `.wav` / `.flac` chapter files from one or more books are sitting directly in a shared folder without matching Album tags.
- **Fix:** Place each multi-file audiobook in its own subfolder (e.g., `Audiobooks/Author/Book Title/01.mp3`, `02.mp3`, …) and click **Rescan**.
- **Alternative (without moving files):** If split parts are flagged in **Duplicates**, open **Duplicates** and choose **Merge Tracks** to join them into a single multi-part audiobook entry.

### My LibriVox / Archive.org folder has extra MP3 files alongside M4B, or missing M4B chapters
- **Extra MP3/OGG copies:** Tomeva automatically picks the preferred format (`.m4b`) and flags the extra copies in a **Redundant Folder Files** banner in Center Stage and in **Duplicates**. Click **Move to Recycle Bin** to reclaim space safely without touching the active book.
- **Single-chapter LibriVox M4B:** Some LibriVox `.m4b` builds contain only one placeholder chapter (`Chapter 001`). Click the **`+ Source`** charm (or **`⋯` → Search Online**) and pick **LibriVox** to fetch the full official chapter list in one click.

### I tried adding a folder and Tomeva said it's already covered (or merged my folders)
- Tomeva prevents duplicate scanning of nested roots. Subfolders inside an already-watched parent are already scanned automatically; adding a higher-level parent folder consolidates nested child roots cleanly while keeping all your edits, notes, and progress intact.

### I edited audio tags in another app, but Rescan didn't refresh them
- **Cause:** Tomeva's incremental scanner skips files whose size and modified timestamp haven't changed (some taggers preserve original file timestamps).
- **Fix:** Edit the book directly inside Tomeva via **`⋯`** (inline **Metadata &amp; Chapters** studio), or remove and re-add that watched folder in the sidebar to force a full re-parse.

### A book shows "DRM Locked" and the Play button is disabled
- **Cause:** The file is encrypted with Audible AAX/AAXC/AA DRM or Apple FairPlay/CENC DRM.
- **Fix:** Tomeva inspects and catalogs DRM files, but only DRM-free files (`.m4b`, `.m4a`, `.mp4`, `.aac`, `.mp3`, `.opus`, `.ogg`, `.oga`, `.webm`, `.mka`, `.flac`, `.wav`) can be played natively.

### Wrong cover art appeared (or a spectrogram image showed up)
- Tomeva automatically ignores Archive.org spectrogram PNGs (`*_spectrogram.png`). If a book still has incorrect or missing artwork, hover over the cover and click **Change Cover** (or use **`⋯` → Search Online** to pull clean cover art from 15 catalogs).

---

## 2. Playback, Audio Studio &amp; Soundwave Issues

### Pressing `Space` doesn't play or pause
- **Cause:** Keyboard focus is currently inside a text field (Search box, Notes, Bookmark note, or Edit studio).
- **Fix:** Click anywhere outside the text input and press `Space`.

### "Audio format could not be decoded or file is unavailable"
- **Cause:** The audio file was moved, renamed, or lives on a disconnected external/network drive.
- **Fix:** Open **Right Inspector → Transfer &amp; File → Show in Explorer** to verify the file path still exists, reconnect the drive if needed, and click **Rescan**.

### Soundwave takes a moment on a very long audiobook, or I moved to a new PC
- **How it works:** Soundwave displays **`Indexing N%`** while building the local `.tomevapks` peak index in the background, then switches to **`✓ Cached`** for instant zooming and scrubbing.
- **Moving PCs without re-indexing:** Export your cache from **Settings → Library → Soundwave Cache → Export Backup** (`.tomeva-wavecache`) and import it on the new PC.

### The Equalizer window is in the way of my chapters
- Drag the **Audio Studio / Equalizer** window (or any other modal in Tomeva) by its title bar to move it anywhere on screen, or double-click its header bar to recenter it.

---

## 3. Read-Along (`.epub`, `.djvu`, `.txt`) &amp; Subtitles (`.srt`)

### My `.djvu` file opened with little or no text
- **Cause:** Pure image-scan `.djvu` files without an embedded OCR text layer (`TXTa`/`TXTz`) don't contain selectable text.
- **Fix:** If your Archive.org folder includes a companion `*_djvu.xml`, `*_djvu.txt`, `.epub`, or `.txt` file, attach that file via **Right Inspector → Read-Along / Subtitles**.

### How do I load separate `.srt` files for every chapter at once?
- In the **Right Inspector → Subtitles / `.srt`**, click **Load `.srt`** and select **multiple `.srt` files** at once (Shift-click or Ctrl-click). Tomeva imports and deduplicates them in one batch and sorts chapters in natural numeric order (`Ch 1, Ch 2, …, Ch 10`).

### Whisper `.srt` generation isn't running in the Portable build
- The Setup installer (`Tomeva-Setup-1.4.0.exe`) bundles the offline Whisper `v1.9.6` runtime automatically. In the lightweight Portable `.exe`, open **Generate `.srt` from eBook** and use the built-in 1-click download button to fetch the Whisper runtime and your preferred speech model locally.

---

## 4. Duplicates &amp; Accidental Merges

### I combined two editions by mistake — how do I separate them?
- **Quick 1-click undo:** Open the combined book, expand **Right Inspector → Transfer &amp; File**, and click **Uncombine**. Tomeva immediately restores the hidden/split entries.
- **Full rollback:** Tomeva saves an automatic `library.pre-combine-*.json` snapshot in `%APPDATA%\tomeva\` before every combine. Open **Settings → Library → Restore** to restore it cleanly.

---

## 5. Chromecast, Audiobookshelf, Android Wi-Fi Sync &amp; USB Issues

### My Chromecast / Google TV isn't showing up (or won't connect)
1. Confirm your PC and Chromecast/TV are on the **same local Wi-Fi network** (not Guest Wi-Fi or isolated VLAN).
2. Allow **Tomeva** through **Windows Defender Firewall** on **Private** networks (mDNS discovery + local HTTP audio stream).
3. Click the **Refresh** icon in the **Cast to TV &amp; Speakers** modal and make sure a DRM-free book is selected.

### My Android phone can't auto-discover this PC on Wi-Fi
1. Confirm both your PC and phone are connected to the **same Wi-Fi network** (avoid Guest Wi-Fi or networks with AP/client isolation enabled).
2. Check **Device Manager → Wi-Fi Sync** shows **Ready**.
3. **Windows Firewall:** Open **Windows Security → Firewall &amp; network protection → Allow an app through firewall** and make sure **Tomeva** is allowed on **Private** networks.
4. **Manual fallback:** Enter the **PC Address** (e.g. `192.168.1.50:8765`) and **6-digit Pairing PIN** shown in Device Manager inside **Tomeva for Android → Sync → Pair / USB**.

### My phone isn't showing up under USB Devices
1. Use a **data-capable** USB cable (many thin cables are charge-only).
2. Unlock your phone, tap the USB notification, and choose **File Transfer (MTP)** (or enable **USB Debugging** in Android Developer Options for faster ADB transfers + 1-click **Launch Tomeva**).
3. Click **Scan Devices** in Device Manager.
4. For SD cards or synced folders, click **Mount Folder** to target any local directory directly.

### Audiobookshelf server connection fails
- Remote (non-LAN) servers require **HTTPS** (`https://...`). Local LAN addresses (`192.168.x.x`, `10.x.x.x`, `localhost`) support HTTP or HTTPS. Verify your API key or username/password in **Settings → Audiobookshelf**.

---

## 6. Windows Installation, Updates &amp; Diagnostics

### Windows Defender SmartScreen says "Windows protected your PC"
- Click **More info → Run anyway**. This warning appears for unsigned independent apps and disappears once Windows reputation builds.

### The app opens slowly or I want to skip the splash screen
- Open **Settings → General** and toggle **Startup Splash Screen** off.

### How do I check for updates, back up, report a bug, or reset Tomeva?
- **Check for Updates:** Open **Settings → About → Check for Updates** (manual only — Tomeva never checks in the background).
- **Backup Library &amp; Soundwave Cache:** Go to **Settings → Library → Export** (JSON library backup) and **Soundwave Cache → Export Backup** (`.tomeva-wavecache`).
- **Reset / Purge:** Go to **Settings → Library → Reset / Clear Library** to choose **Clear Library Only** or **Full Reset** (protected by a two-step **Danger** confirmation dialog; never modifies or deletes your audio files on disk).
- **Diagnostic Logs &amp; Bug Reports:** Open **Settings → About → Report Issue** to open a pre-filled GitHub Issue or email with system diagnostics and recent sanitized lines from `%APPDATA%\tomeva\tomeva.log` (no book titles, local paths, or PINs included), or export/reveal the `.log` file directly.
- **Data folder:** Go to **Settings → Library → Open Folder** (`%APPDATA%\tomeva\`).
