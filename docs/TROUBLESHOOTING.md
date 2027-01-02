# Tomeva Troubleshooting Guide

Quick fixes for common scanning, cover art, merging, waveform, Read-Along, playback, TV casting, Android sync, and Windows setup issues.

---

## 1. Library, Scanning &amp; Downloads

### Chapters of one book showed up as separate audiobooks
- **Why:** Loose `.mp3`, `.m4a`, `.wav`, or `.flac` files from different books are sitting together in the same folder without matching Album tags.
- **Fix:** Give each multi-file audiobook its own subfolder (e.g. `Audiobooks/Author/Book Title/01.mp3`, `02.mp3`, …) and click **Rescan**.
- **Without moving files:** If the split parts appear in **Duplicates**, open **Duplicates** and choose **Merge Tracks** to join them into one audiobook.

### My LibriVox / Archive.org folder has extra MP3 copies next to an M4B, or missing chapters
- **Extra MP3 copies:** Tomeva automatically chooses the best version (`.m4b`) and shows an **Extra Folder Files** banner in the Book View and in **Duplicates**. Click **Move to Recycle Bin** to free up space safely without touching the active book.
- **Only 1 chapter in a LibriVox M4B:** Some LibriVox `.m4b` files ship with a single placeholder chapter (`Chapter 001`). Click the **`+ Source`** badge (or **`⋯` → Search Online**) and pick **LibriVox** to load the full chapter list in one click.

### Tomeva said a folder is already covered (or merged my folders)
- Tomeva automatically prevents double-scanning when one folder sits inside another. Subfolders inside a watched folder are already included; adding a higher-level parent folder merges the nested subfolders cleanly while keeping all your edits, notes, and progress.

### I edited tags in another program, but Rescan didn't update them
- **Why:** Fast scanning skips files whose size and modified date haven't changed (some tag editors keep the original file date).
- **Fix:** Edit the book inside Tomeva via **`⋯`**, or remove and re-add that folder in the sidebar to force a fresh scan.

### A book says "DRM Locked" and won't play
- **Why:** The file is copy-protected (Audible `.aax` / `.aaxc` / `.aa` or Apple FairPlay).
- **Fix:** Tomeva lists and inspects locked files, but only DRM-free files (`.m4b`, `.m4a`, `.mp4`, `.aac`, `.mp3`, `.opus`, `.ogg`, `.oga`, `.webm`, `.mka`, `.flac`, `.wav`) can be played directly.

### Wrong cover art showed up
- Tomeva automatically skips Archive.org audio-graph images when picking covers. To change any cover, hover over it and click **Change Cover** (or use **`⋯` → Search Online** to pull clean cover art from 15 sources).

---

## 2. Playback, Merging, Audio Studio &amp; Soundwave

### Pressing `Space` doesn't play or pause
- **Why:** Your cursor is currently inside a text box (Search, Notes, Bookmarks, or the Editor).
- **Fix:** Click anywhere outside the text box and press `Space`.

### "Audio format could not be decoded or file is unavailable"
- **Why:** The audio file was moved, renamed, or lives on an external drive that isn't plugged in.
- **Fix:** Open **Details Panel → Transfer &amp; File → Show in Explorer** to check the file location, reconnect the drive if needed, and click **Rescan**.

### Merging a large multi-file book to `.m4b` or `.opus` takes a little while
- **Why:** When tracks have different audio sample rates, channel counts, or formats (such as mixed `.mp3` and `.m4a` chapters), Tomeva automatically normalises them so chapter timestamps stay exact and the merged file plays cleanly everywhere.
- **Tip:** Your original files are never touched during merging, and you can keep listening while the export runs.

### Soundwave takes a moment on a very long book, or I switched PCs
- **How it works:** Soundwave shows **`Indexing N%`** while building the local waveform in the background, then switches to **`✓ Cached`** for instant zooming.
- **Moving PCs without waiting:** Export your cache under **Settings → Library → Soundwave Cache → Export Backup** and import it on the new PC.

### The Audio Studio / Equalizer window is covering my chapters
- Drag the **Audio &amp; Equalizer** window (or any popup in Tomeva) by its title bar to move it out of the way, or double-click its header to recenter it.

---

## 3. Read-Along eBooks &amp; Subtitles (`.srt`)

### My `.djvu` file opened with little or no text
- **Why:** Some `.djvu` files are scanned images only, without a searchable text layer inside.
- **Fix:** If your Archive.org folder also includes a `*_djvu.xml`, `*_djvu.txt`, `.epub`, or `.txt` file, attach that file via **Details Panel → Read-Along / Subtitles**.

### How do I load separate `.srt` subtitle files for every chapter at once?
- In **Details Panel → Subtitles**, click **Load `.srt`** and select **all of your `.srt` files at once** (Shift-click or Ctrl-click). Tomeva loads them together and sorts chapters in natural number order (`Ch 1, Ch 2, …, Ch 10`).

### Offline subtitle generation isn't installed in the Portable version
- The standard installer (`Tomeva-Setup-1.4.1.exe`) includes the offline subtitle engine automatically. In the lightweight Portable `.exe`, open **Generate `.srt` from eBook** and click the built-in download button to fetch the engine and speech model locally.

---

## 4. Duplicates &amp; Accidental Merges

### I combined two books by mistake—how do I undo it?
- **1-click undo:** Open the book, expand **Details Panel → Transfer &amp; File**, and click **Uncombine** to restore the separate entries immediately.
- **Backup restore:** Tomeva saves an automatic backup before every merge in `%APPDATA%\tomeva\`. Go to **Settings → Library → Restore** to roll back cleanly.

---

## 5. TV Casting, Audiobookshelf &amp; Android Sync

### My Chromecast or Google TV isn't showing up
1. Make sure your PC and TV are on the **same home Wi-Fi network** (not Guest Wi-Fi).
2. Allow **Tomeva** through **Windows Defender Firewall** on **Private** networks.
3. Click the **Refresh** button in **Cast to TV &amp; Speakers** and make sure a DRM-free audiobook is selected.

### My Android phone can't find this PC on Wi-Fi (or QR pairing won't connect)
1. Confirm both your PC and phone are on the **same home Wi-Fi** (avoid Guest Wi-Fi, active phone/PC VPNs, or networks with device isolation).
2. Check that **Device Manager → Wi-Fi Sync** shows **Ready**.
3. **Windows Firewall:** Open **Windows Security → Firewall &amp; network protection → Allow an app through firewall** and make sure **Tomeva** is allowed on **Private** networks.
4. **QR Code or Manual PIN:** Click **Show QR Code** in Device Manager and scan it from **Tomeva for Android → Sync → Scan Desktop QR Code**—or type the **PC Address** (e.g. `192.168.1.50:8765`) and **6-digit Pairing PIN** manually.
5. **Router changed your PC's Wi-Fi address:** Tomeva automatically reconnects after IP changes on the same network; if your phone still shows offline, pull down to refresh in the Android **Sync** tab.

### A large Wi-Fi book transfer paused when I walked away from Wi-Fi
- Tomeva for Android automatically remembers partial downloads for up to **24 hours** and resumes right where it left off once back on home Wi-Fi—no need to start over from 0%.

### My phone doesn't show up under USB Devices
1. Use a **data-capable** USB cable (some charging cables don't carry data).
2. Unlock your phone, tap the USB notification, and pick **File Transfer** (or enable **USB Debugging** for faster transfers).
3. Click **Scan Devices** in Device Manager.
4. For SD cards or USB sticks, click **Mount Folder** to choose any folder directly.

### Audiobookshelf won't connect
- Remote servers outside your home network require **HTTPS** (`https://...`). Local home network addresses (`192.168.x.x`, `10.x.x.x`, `localhost`) support HTTP or HTTPS. Double-check your login or API key under **Settings → Audiobookshelf**.

---

## 6. Windows Setup, Updates &amp; Reporting Bugs

### Windows SmartScreen says "Windows protected your PC"
- Click **More info → Run anyway**. This notice is normal for unsigned independent apps and goes away as Windows builds trust in the release.

### I want to skip the startup screen
- Go to **Settings → General** and switch **Startup Splash Screen** off.

### How do I check for updates, back up, report a bug, or reset Tomeva?
- **Check for Updates:** Open **Settings → About → Check for Updates** (manual only—Tomeva never checks silently in the background).
- **Backups:** Go to **Settings → Library → Export** (library backup) and **Soundwave Cache → Export Backup** (saved waveforms).
- **Reset Tomeva:** Go to **Settings → Library → Reset / Clear Library** (`Clear Library Only` or `Full Reset`, behind a 2-step confirmation—never deletes your audio files).
- **Report a Bug:** Open **Settings → About → Report Issue** to create a pre-filled GitHub Issue with system info and privacy-safe logs (book titles, folder paths, and PINs are automatically removed).
- **Data folder:** Go to **Settings → Library → Open Folder** (`%APPDATA%\tomeva\`).
