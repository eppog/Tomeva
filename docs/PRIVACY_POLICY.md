# Privacy Policy for Tomeva

*Effective Date: December 31, 2026*

Tomeva ("Tomeva for Windows" and "Tomeva for Android") is built as a local-first audiobook player and library organizer. We do not operate user accounts, telemetry servers, behavioral analytics, or advertising SDKs, and we never sell or share your personal data.

## 1. Data Stored Locally on Your Device
All library information—such as audiobook metadata, cover artwork, reading progress, bookmarks, chapter markers, notes, listening statistics, equalizer profiles, cached soundwave peaks, and app preferences—is stored locally in your device's storage and/or the user-selected Audiobooks folder. Removing the app, clearing app storage, or running **Reset / Clear Library** deletes Tomeva's internal database; files in your external Audiobooks folders remain under your control. Optional JSON library backups (`Export` / `Restore`) and Soundwave Cache archives (`.tomeva-wavecache`) are written strictly to the folder or file you select.

## 2. Permissions &amp; Local Storage Access
- **Storage / Folder Access (SAF):** Used strictly to read and organize your audiobooks, cover art, Read-Along eBooks (`.epub`, `.djvu`, `.txt`), sidecar metadata (`metadata.json`, `*_meta.xml`, `.cue`, `.srt`, `openbook.json`), and saved offline downloads inside the folder you choose.
- **Local Network / Wi-Fi Permissions:** Used when pairing directly with Tomeva for Windows over your local Wi-Fi network, casting to Chromecast devices, or connecting to a self-hosted Audiobookshelf server you explicitly configure.
- **Foreground Playback / Media Notification &amp; Motion Sensors:** Used for background audio playback, headset button controls, and optional Shake-to-Extend Sleep Timer / Flip-to-Pause features. Motion sensor events are processed strictly on-device in memory and are never recorded or transmitted.

## 3. Optional Network Features
Network connections occur only when you actively initiate them or configure an optional server connection — Tomeva never phones home or checks for updates silently in the background:
- **Local Wi-Fi Sync with Tomeva for Windows:** Transfers audiobooks, artwork, progress, bookmarks, and notes directly over your local network using a persistent 6-digit pairing PIN (which you can regenerate anytime). No data passes through third-party cloud relays.
- **Self-Hosted Audiobookshelf Server (Optional):** When you enter your own Audiobookshelf server URL and login credentials or API key, Tomeva stores that server address and authentication token locally on your device solely to communicate directly with your chosen server for library browsing, streaming, offline saving, and progress synchronization. HTTPS is required for public remote servers. Credentials and tokens are never sent to Tomeva developers or any third party.
- **Online Metadata &amp; Cover Lookup (Optional):** When you trigger an online metadata search, Batch Auto-Fill, or Preferred Source fetch, Tomeva sends only your search query (book title, author, or ASIN/ISBN) to public catalog endpoints (such as Audible/Audnexus, LibriVox, Archive.org, Apple Books/iTunes, Storytel, Goodreads, Google Books, Open Library, MusicBrainz, FantLab, and Wikipedia) to retrieve book details, chapters, and cover art.
- **Manual Check for Updates (Optional, Windows Desktop):** Only when you click **Check for Updates** in **Settings → About**, Tomeva queries the public GitHub Releases API (`api.github.com/repos/eppog/Tomeva/releases/latest`) to compare version numbers. Nothing is sent automatically on startup.
- **Offline Whisper Model Downloads (Optional, Windows Desktop):** If you choose to download a Whisper speech model or runtime inside the eBook → `.srt` modal, Tomeva downloads the selected model file directly from Hugging Face / GitHub Releases onto your local drive. All speech recognition then runs 100% offline.
- **Google Cast (Optional):** Loads the Google Cast Receiver framework (`gstatic.com`) and streams local audio, cover art, and optional captions directly over your local Wi-Fi LAN to a Chromecast or Google TV device you select.
- **Google Play Store / Play Billing:** When In-App Purchases or paid listings are used on Google Play, payment processing is handled solely by Google Play Billing under Google's Privacy Policy.
- **Diagnostic Logs (`tomeva.log`, Optional User-Initiated Support):** Tomeva keeps a small, locally stored rolling diagnostic log of recent app errors with file paths, URIs, PINs, and credentials scrubbed. Nothing is ever uploaded automatically — diagnostic summaries or the `.log` file are shared only when you explicitly choose **Report Issue**, **Save / Send Log**, or **Copy Diagnostics**.

## 4. Children's Privacy
Tomeva does not knowingly collect personal information from children or any other users.

## 5. Changes to This Policy
Updates to this Privacy Policy will be published in the Tomeva repository alongside app releases.

## 6. Contact
For privacy questions or support, please open an issue in the public Tomeva repository on GitHub (`https://github.com/eppog/Tomeva`).
