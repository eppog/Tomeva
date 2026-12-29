# Changelog

## v1.3.0 — Center-Stage Inline Studio, Card Badges, Chapter Hierarchy & Download Site

- **Center-Stage Inline Metadata &amp; Chapter Editor (`⋯`):** Replaced the metadata popup overlay with a clean Center-Stage inline editor supporting manual **Metadata** and **Chapter Builder** (**From–To** timestamps, inline `+ Insert Above/Below`, `.txt`/`.cue`/`.json` TOC import, **Shift / Split**, timeline scrubber, **Book / Part** &amp; section role tags, and `.txt`/`.cue` export).
- **Book Card Status Badges &amp; 16-Color Collection Outlines:** Grid &amp; Table views now show **Favorite** hearts, **Finished** green checkmarks, and **Listening** amber headphones alongside 16 unique collection colors and matching colored card outlines.
- **Active Chapter Play Indicator &amp; Hierarchy:** Highlights the currently playing chapter with a **Play** icon, explicit **Starts** / **Duration** headers, **Book / Part** nesting, and `Intro`, `Prologue`, `Epilogue`, `Citation`, and `Outro` role badges.
- **PC-Side `Sync Now` &amp; Configurable `Sync Options`:** Trigger a 2-way Wi-Fi sync directly from Windows and choose exactly which categories sync (playback progress &amp; status, bookmarks/favorites/ratings, collections, basic metadata &amp; chapters, cover art, plus Pro categories when connected to **Tomeva Pro for Android**). Unchecked items are protected from being overwritten in either direction.
- **Accurate Wi-Fi vs. USB Badges &amp; Reset Safety:** Sidebar and Device Manager accurately distinguish **Wi-Fi** vs. **USB** connections and Wireless Debugging (`Wi-Fi (ADB)`), split semicolon-separated genre tags cleanly, and add **Settings → Library → Reset / Clear Library** (`Clear Library Only` vs. `Full Reset`) behind a two-step **Danger** confirmation prompt.
- **Reliability, Security &amp; Licensing Updates:** Improved local library save reliability on Windows, strengthened local Wi-Fi companion sync security and network safeguards, refined modal keyboard shortcuts, and bundled `THIRD_PARTY_LICENSES.txt` (FFmpeg GPLv3, Inter OFL-1.1, and MIT notices).
- **Public Download Website &amp; Privacy Policy:** Published the static GitHub Pages hub (`https://eppog.github.io/Tomeva/`) and synced [Privacy Policy](docs/PRIVACY_POLICY.md) / HTML mirror.

## v1.2.1 — Diagnostics, Bug Reporting & About Refresh

- **Updated About Tab &amp; Bug Reporting:** Added Supported Formats card, quick links (**Releases**, **Tomeva for Android**, **User Guide**, **Privacy Policy**, **Report Issue**), one-click **Copy Diagnostics**, sanitized local diagnostic logs (`tomeva.log`), and 6-language parity.
- **Settings Modal &amp; Icon Polish:** Expanded Settings modal height cleanly without vertical scrollbars, updated floating modal notifications, and unified neutral-at-rest icon styling across Windows and Android.

## v1.2.0 — Expanded Format Support, Sidecar Import & UI Fixes

- **More Audio Formats:** Added native scanning & playback support for `.mp4`, `.aac`, `.oga`, `.webm`, and `.mka` audiobooks.
- **Legacy Audible `.aa` DRM Detection:** Clearly detects and flags legacy Audible `.aa` files alongside `.aax` and `.aaxc` instead of silently skipping them.
- **Audiobookshelf `metadata.json` Sidecar Import:** Automatically fills missing book metadata (title, author, narrator, series, year, publisher, ISBN/ASIN, genres, description, and chapters) from sidecar `metadata.json` files without overwriting existing tags.
- **Bug Fixes:** Fixed bottom clipping in the Edit Book Details modal so all fields and chapters scroll cleanly; removed the duplicate **Send to Android** button in the Inspector's **Transfer & File** section when a phone is already paired.

## v1.1.1 — Faster Companion Opus Transfers & Live Progress

- **Live Conversion Progress:** Displays smooth `0% → 100%` progress when preparing compact Opus transfers for **Tomeva Pro for Android**, preventing stalls on long audiobooks.
- **3–4× Faster Opus Transfers:** Improved speech encoding speed so transfers begin much faster while preserving chapters and clear narration.

## v1.1.0 — Seamless 2-Way Android Sync, Status Hub & 1-Click Send

- **Streamlined Devices & Sync Hub:** Once your phone is paired, the IP/PIN and USB sections tuck cleanly behind **Show Pairing PIN** and **USB & Folders** toggles, highlighting your connected phone and a searchable **Send Books to `<Phone Name>` (Wi-Fi)** picker.
- **Full Conflict-Safe 2-Way Wi-Fi Sync:** Bidirectionally syncs playback position, reading status (`New` / `Started` / `Finished`), playback speed, **Notes** (`Characters`, `Locations`, `General` — blank fields never overwrite existing notes), **Bookmarks** (including deletions), **Ratings**, **Favorites**, **Collections**, **Metadata & Chapters**, and **Cover Art** with **Tomeva for Android**.
- **1-Click Send to Phone & Phone-to-PC Uploads:** Send individual or multi-selected audiobooks straight to your paired phone over local Wi-Fi with live transfer progress, and receive audiobooks sent from your phone.
- **On-the-Fly Companion Opus Support:** Transparently transcodes tracks to compact `.opus` during Wi-Fi downloads when requested by **Tomeva Pro for Android**.

## v1.0.0 — Initial Release

- **Library & Scanner:** Fast incremental folder scanning for `.m4b`, `.m4a`, `.mp3`, `.opus`, `.ogg`, `.flac`, `.wav`, `.aax`, and `.aaxc`, smart multi-file/multi-disc/multi-part grouping, and binary DRM detection.
- **Center-Stage Book View & Resizable Inspector:** Clean rounded floating workspace, drag-resizable sidebar & right inspector with hover-reveal controls, Overview & color-coded genre pills, auto-saving Notes (`Characters`, `Locations`, `General Notes`), and Bookmarks.
- **Desktop Player:** Enhanced full-width SeekBar with Book/Chapter zoom, chapter markers, hover previews, playback speed (`0.75x–2.5x`), sleep timer (`15–60 min` / End of Chapter), quick bookmarks, and `Space` shortcut.
- **Collections & Multi-Select:** Color-coded collections, bulk select mode, and unified **Add to Existing / Create Collection** modal.
- **Duplicate Detector, Combine & Uncombine:** Automatic duplicate grouping (ASIN/ISBN, normalized Title & Author with runtime/narrator guards, identical file size & duration), **Keep Best Audio** and **Merge Tracks** combine modes, persistent rescan suppression, automatic safety backups, and one-click **Uncombine**.
- **Android Companion Sync & USB Manager:** Local Wi-Fi sync with automatic discovery and 6-digit Pairing PIN, saved paired devices, live app detection, plus USB (ADB/MTP) & mounted folder transfers.
- **Themes, 6 Languages & Packaging:** Dark/Light themes, offline localization (`en`, `pt`, `es`, `fr`, `de`, `it` with country flags), JSON library backup/restore, and Windows Setup + Portable `.exe` builds.
