# Tomeva Troubleshooting Guide

Use this guide to resolve common scanning, playback, Android sync, and Windows installation issues.

---

## 1. Library &amp; Scanning Issues

### Multiple chapters appeared as separate audiobooks
- **Cause:** Loose `.mp3` / `.wav` / `.flac` chapter files from one or more books are sitting directly in a shared folder without matching Album tags.
- **Fix:** Place each multi-file audiobook in its own subfolder (e.g., `Audiobooks/Author/Book Title/01.mp3`, `02.mp3`, …) and click **Rescan**.
- **Alternative (without moving files):** If split parts are flagged in **Duplicates**, open **Duplicates** and choose **Merge Tracks** to join them into a single multi-part audiobook entry.

### I edited audio tags in another app, but Rescan didn't refresh them
- **Cause:** Tomeva's incremental scanner skips files whose size and modified timestamp haven't changed (some taggers preserve original file timestamps).
- **Fix:** Edit the book directly inside Tomeva via **`⋯`** (inline **Metadata &amp; Chapters** editor), or remove and re-add that watched folder in the sidebar to force a full re-parse.

### A book shows "DRM Locked" and the Play button is disabled
- **Cause:** The file is encrypted with Audible AAX/AAXC/AA DRM or Apple FairPlay/CENC DRM.
- **Fix:** Tomeva inspects and catalogs DRM files, but only DRM-free files (`.m4b`, `.m4a`, `.mp4`, `.aac`, `.mp3`, `.opus`, `.ogg`, `.oga`, `.webm`, `.mka`, `.flac`, `.wav`) can be played natively.

### Wrong cover art appeared for a book
- **Fix:** Open the book, hover over the cover art, and click **Change Cover** (or click **`⋯` → Change Cover**) to pick any `.jpg`, `.png`, or `.webp` image.

---

## 2. Playback Issues

### Pressing `Space` doesn't play or pause
- **Cause:** Keyboard focus is currently inside a text field (Search box, Notes, Bookmark note, or Edit modal).
- **Fix:** Click anywhere outside the text input and press `Space`.

### "Audio format could not be decoded or file is unavailable"
- **Cause:** The audio file was moved, renamed, or lives on a disconnected external/network drive.
- **Fix:** Open **Right Inspector → Transfer &amp; File → Show in Explorer** to verify the file path still exists, reconnect the drive if needed, and click **Rescan**.

---

## 3. Duplicates &amp; Accidental Merges

### I combined two editions by mistake — how do I separate them?
- **Quick 1-click undo:** Open the combined book, expand **Right Inspector → Transfer &amp; File**, and click **Uncombine**. Tomeva immediately restores the hidden/split entries.
- **Full rollback:** Tomeva saves an automatic `library.pre-combine-*.json` snapshot in `%APPDATA%\tomeva\` before every combine. Open **Settings → Library → Restore** to restore it cleanly.

---

## 4. Android Wi-Fi Sync &amp; USB Issues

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

---

## 5. Windows Installation &amp; Startup

### Windows Defender SmartScreen says "Windows protected your PC"
- Click **More info → Run anyway**. This warning appears for unsigned independent apps and disappears once Windows reputation builds.

### The app opens slowly or I want to skip the splash screen
- Open **Settings → General** and toggle **Startup Splash Screen** off.

### How do I back up, report a bug, or reset Tomeva completely?
- **Backup:** Go to **Settings → Library → Export** to save a JSON backup.
- **Reset / Purge:** Go to **Settings → Library → Reset / Clear Library** to choose **Clear Library Only** or **Full Reset** (protected by a two-step **Danger** confirmation dialog; never modifies or deletes your audio files on disk).
- **Diagnostic Logs &amp; Bug Reports:** Open **Settings → About → Report Issue** to open a pre-filled GitHub Issue or email with system diagnostics and recent sanitized lines from `%APPDATA%\tomeva\tomeva.log` (no book titles, local paths, or PINs included), or export/reveal the `.log` file directly.
- **Data folder:** Go to **Settings → Library → Open Folder** (`%APPDATA%\tomeva\`).
