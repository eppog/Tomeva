# Privacy Policy for Tomeva

*Effective Date: January 2, 2027*

Tomeva ("Tomeva for Windows" and "Tomeva for Android") is built to keep your audiobook library completely private and on your own devices. We do not run user accounts, tracking services, analytics, or advertising SDKs, and we never collect, sell, or share your personal data.

## 1. Data Stored Only on Your Device
All of your library information—such as book titles, covers, listening progress, bookmarks, chapter markers, notes, listening stats, physical source tags, equalizer presets, saved audio waveforms, and app settings—is stored locally on your device and/or inside the Audiobooks folder you select. Uninstalling the app, clearing app storage, or running **Reset / Clear Library** removes Tomeva's internal data; the audio files inside your own folders stay under your control (and **Smart Finished-Book Offload** on Android only removes local audio copies you explicitly choose to offload while keeping your cover, bookmarks, and notes). Optional library backups (`Export` / `Restore`) and waveform cache backups are saved only where you choose.

## 2. Permissions &amp; Local Folder Access
- **Storage / Folder Access:** Used only to read and organise your audiobooks, cover images, Read-Along eBooks (`.epub`, `.djvu`, `.txt`), included book info files (`metadata.json`, `*_meta.xml`, `.cue`, `.srt`, `openbook.json`), and offline downloads inside the folders you pick.
- **Local Network / Wi-Fi Access:** Used only when pairing, streaming, or syncing with Tomeva for Windows over your home Wi-Fi, casting to a Chromecast or Google TV, or connecting to a self-hosted Audiobookshelf server you enter yourself.
- **QR Code Pairing with Zero Camera Permission (Android):** Scanning your PC's pairing QR code uses Google Play Services' built-in system code scanner. **Tomeva never requests or holds Camera permission**—Google Play Services returns only the scanned local pairing text directly to Tomeva without sharing camera frames or photos.
- **Background Playback &amp; Motion Sensors (Android):** Used to keep audio playing when the screen is off, support headset buttons and Android Auto, keep active Wi-Fi transfers running when the screen locks, and power optional Shake-to-Extend Sleep Timer / Flip-to-Pause controls. Motion sensor data stays strictly in memory on your phone and is never saved or sent anywhere.

## 3. Optional Online Features
Tomeva never connects to the internet silently in the background. Network connections only happen when you click a feature or configure your own server:
- **Home Wi-Fi Sync &amp; Streaming Between Windows and Android:** Transfers audiobooks, covers, progress, bookmarks, notes, physical source badges, and collections—or streams your currently playing PC audiobook—directly over your home Wi-Fi using QR code or 6-digit PIN pairing (which you can reset anytime). Nothing passes through external cloud servers.
- **Self-Hosted Audiobookshelf Server (Optional):** When you enter your own Audiobookshelf server address and login or API key, Tomeva stores those details locally on your device solely to talk directly to your server. HTTPS is required for remote servers outside your home network. Your credentials are never sent to us or any third party.
- **Online Book Info &amp; Cover Lookup (Optional):** When you search online, auto-fill missing details, or fetch from a chosen source (on Windows or Android Pro), Tomeva sends only your search query (book title, author, or ASIN/ISBN) to public book catalogs (Audible, LibriVox, Archive.org, Apple Books/iTunes, Storytel, Goodreads, Google Books, Open Library, MusicBrainz, FantLab, and Wikipedia) to retrieve book details, chapters, and covers.
- **Manual Check for Updates (Optional, Windows):** Only when you click **Check for Updates** in **Settings → About**, Tomeva checks the public GitHub Releases page to see if a newer version is out. Nothing runs automatically on startup.
- **Offline Subtitle Engine Downloads (Optional, Windows):** If you choose to download a speech model or subtitle engine inside the eBook → `.srt` tool, Tomeva downloads those files directly from Hugging Face / GitHub Releases onto your PC. All subtitle generation then runs 100% offline.
- **Google Cast / Chromecast (Optional):** Loads Google's standard Cast receiver (`gstatic.com`) and streams your audio, cover art, and optional captions directly over your home Wi-Fi to the TV or speaker you choose.
- **Google Play Store / Play Billing (Android):** When the optional one-time **Tomeva Pro** unlock is purchased on Google Play, payment processing and purchase restoration are handled solely by Google Play Billing under Google's Privacy Policy.
- **Optional Bug Reports (`tomeva.log`):** Tomeva keeps a small local error log on your device with book titles, folder paths, PINs, and login details automatically stripped out. Nothing is ever uploaded on its own—logs are only shared if you choose **Report Issue**, **Save / Send Log**, or **Copy Diagnostics**.

## 4. Children's Privacy
Tomeva does not knowingly collect personal information from children or any other users.

## 5. Changes to This Policy
Updates to this Privacy Policy will be published in the Tomeva repository alongside app releases.

## 6. Contact
For privacy questions or support, please open an issue in the public Tomeva repository on GitHub (`https://github.com/eppog/Tomeva`).
