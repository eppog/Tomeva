# Changelog

## v1.4.0 — Warm Literary Overhaul, 10-Band Audio Studio, Convert/Embed/Export, DjVu Read-Along & Streamlined Chapter Studio

- **Warm Literary Library Redesign &amp; Cloth-Bound Placeholders:** Bundled offline `Newsreader`, `Plus Jakarta Sans`, and `IBM Plex Mono` typography, refined warm parchment Light Mode &amp; warm espresso Dark Mode, burnished brass accents, 4-family color-coded format badges (`M4B`, `MP3`, `OPUS`, `FLAC`), shared deterministic **cloth-bound placeholder covers** across Center Stage, Library Grid/List, Player &amp; Modals, minimum window resize bounds, hover-reveal sidebar/inspector chevrons, wider scroll-free Settings modal, and **globally draggable modals** (including the EQ studio window; double-click any header to recenter).
- **10-Band ISO Audio Studio:** 10-band graphic equalizer (`32 Hz` – `16 kHz`) with live brass response curve, **Voice Leveler** (dynamic compression), **De-Esser** (`6.8 kHz`), **Volume Boost (`0–15 dB`)**, **Skip Silence**, **Noise Reduction**, **Pitch Shift**, **7 built-in audiobook presets**, and saved **Sound Profiles**.
- **Overhauled Edit Metadata &amp; Chapters Studio:**
  - **Quick Text Cleanup:** Clean 1-row `Title Case`, `Sentence Case`, and `Cleanup Only` bar in the Metadata tab.
  - **Collapsible Soundwave:** Collapsible high-res Soundwave with **`✓ Cached`** / **`Indexing N%`** status pill, compact `− / Zoom ▾ / +` &amp; `< Playhead >` controls, high-contrast light-mode crimson playhead, and right-click `START` / `END` range pins.
  - **Fused 3-Tool Chapters Bar:** Unified **`Get Chapters`** (`From eBook` · `Paste / File` · `Silence Scan` + `Fetch Online ↗`), **`Rename`** (**Template Mode** with starter pills like `Chapter 1: Title`, `Title Only`, `I. Title`, `01. Title`, `Chapter One: Title`, `{n}`/`{0n}`/`{roman}`/`{word}`/`{title}`/`{raw}` tokens, stacked double-numbering cleanup, live preview &amp; collapsible *Find &amp; Replace*), **`Timing`** (`Shift Markers` &amp; `Equal Split`), single **`Export ▾`** menu (`.txt` / `.cue`), and de-cluttered chapter rows (`▶` + `⋯` action menu).
- **15-Source Online Catalog, Archive.org, Upgraded LibriVox &amp; Origin Charms:** Added **Archive.org**, **Goodreads**, **Storytel**, and **FantLab**; upgraded **LibriVox** to return complete chapter lists, readers, covers, genres &amp; summaries; added offline Archive.org/LibriVox `*_meta.xml` sidecar parsing and automatic spectrogram cover filtering; added **Source Physical Media charms** (`CD`, `MP3 CD`, `Cassette`, `Vinyl`, `Reel`, `Playaway`, `Radio`, `Digital`) and a per-book **Preferred Audiobook Origin Source** (`+ Source` charm with auto-fetch &amp; re-fetch, plus global default catalog in Settings).
- **Pure-TypeScript DjVu &amp; Text Read-Along + Multi-SRT Support:** Added native MIT-licensed **DjVu v3** (`.djvu`, `NAVM` bookmarks, Archive.org `*_djvu.xml` / `*_djvu.txt`) and plain text (`.txt`) support alongside **2-Page Book Spread EPUB Read-Along** (6 fonts, Dark/Sepia/Light paper, minified player, inline word/phrase highlighting) and **Offline Whisper `v1.9.6` eBook → `.srt` alignment** — plus **multi-file `.srt` import** in the Inspector, natural `.srt` chapter sorting, and **CC Subtitle Styling** in the Player Bar.
- **Smart Multi-Folder Consolidation, Multi-Quality Deduplication &amp; Deep Audio Scan:** Adding a parent folder automatically consolidates nested child roots; Archive.org/LibriVox bundles containing both M4B and MP3/OGG copies automatically prefer the best format, self-heal stale chapters on rescan, and show a safe **Move Redundant Files to Recycle Bin** banner. Also added **Chapter Structure Fingerprinting**, **Exact-Runtime Cross-Format Match**, **Multi-Part / Split-Disc detection**, on-demand **Deep Audio Scan** (audio-payload hash + FFmpeg speech-cadence acoustic fingerprinting), **Not a Duplicate** dismiss/restore, and per-copy Recycle Bin cleanup.
- **Unified `Convert, Embed & Export` Studio:** Losslessly embed metadata, cover art &amp; chapters (`Keep Original`), convert any DRM-free book (`M4B`, `M4A`, `MP3`, `FLAC`, `WAV`, `OGG`) to compact **Opus (`.opus`)** with portable embedded Vorbis `CHAPTER001` chapters &amp; cover art, or create a single chapterized **M4B (`.m4b`)** (including multi-file merging) with live size estimates and Recycle Bin options.
- **Soundwave Cache Backup/Restore, Listening Heatmap, Cast `v9`, Per-Book Sync &amp; Manual Updates:** Export/import your local waveform index (`.tomeva-wavecache`) when moving PCs; track listening with a 7-Day bar chart &amp; **30-Day heatmap**; cast with Warm Espresso OLED-safe **Tomeva TV Receiver `v9`** and clearer Wi-Fi device cards; control Android sync per book with **Allow Sync** toggles and targeted **Sync with `<Phone>`**; check for new releases manually via **Settings → About → Check for Updates**; and enjoy every Windows desktop feature 100% free (with an optional **Support Tomeva on Ko-fi** link in About).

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

- **More Audio Formats:** Added native scanning &amp; playback support for `.mp4`, `.aac`, `.oga`, `.webm`, and `.mka` audiobooks.
- **Legacy Audible `.aa` DRM Detection:** Clearly detects and flags legacy Audible `.aa` files alongside `.aax` and `.aaxc` instead of silently skipping them.
- **Audiobookshelf `metadata.json` Sidecar Import:** Automatically fills missing book metadata (title, author, narrator, series, year, publisher, ISBN/ASIN, genres, description, and chapters) from sidecar `metadata.json` files without overwriting existing tags.
- **Bug Fixes:** Fixed bottom clipping in the Edit Book Details modal so all fields and chapters scroll cleanly; removed the duplicate **Send to Android** button in the Inspector's **Transfer &amp; File** section when a phone is already paired.

## v1.1.1 — Faster Companion Opus Transfers & Live Progress

- **Live Conversion Progress:** Displays smooth `0% → 100%` progress when preparing compact Opus transfers for **Tomeva Pro for Android**, preventing stalls on long audiobooks.
- **3–4× Faster Opus Transfers:** Improved speech encoding speed so transfers begin much faster while preserving chapters and clear narration.

## v1.1.0 — Seamless 2-Way Android Sync, Status Hub & 1-Click Send

- **Streamlined Devices &amp; Sync Hub:** Once your phone is paired, the IP/PIN and USB sections tuck cleanly behind **Show Pairing PIN** and **USB &amp; Folders** toggles, highlighting your connected phone and a searchable **Send Books to `<Phone Name>` (Wi-Fi)** picker.
- **Full Conflict-Safe 2-Way Wi-Fi Sync:** Bidirectionally syncs playback position, reading status (`New` / `Started` / `Finished`), playback speed, **Notes** (`Characters`, `Locations`, `General` — blank fields never overwrite existing notes), **Bookmarks** (including deletions), **Ratings**, **Favorites**, **Collections**, **Metadata &amp; Chapters**, and **Cover Art** with **Tomeva for Android**.
- **1-Click Send to Phone &amp; Phone-to-PC Uploads:** Send individual or multi-selected audiobooks straight to your paired phone over local Wi-Fi with live transfer progress, and receive audiobooks sent from your phone.
- **On-the-Fly Companion Opus Support:** Transparently transcodes tracks to compact `.opus` during Wi-Fi downloads when requested by **Tomeva Pro for Android**.

## v1.0.0 — Initial Release

- **Library &amp; Scanner:** Fast incremental folder scanning for `.m4b`, `.m4a`, `.mp3`, `.opus`, `.ogg`, `.flac`, `.wav`, `.aax`, and `.aaxc`, smart multi-file/multi-disc/multi-part grouping, and binary DRM detection.
- **Center-Stage Book View &amp; Resizable Inspector:** Clean rounded floating workspace, drag-resizable sidebar &amp; right inspector with hover-reveal controls, Overview &amp; color-coded genre pills, auto-saving Notes (`Characters`, `Locations`, `General Notes`), and Bookmarks.
- **Desktop Player:** Enhanced full-width SeekBar with Book/Chapter zoom, chapter markers, hover previews, playback speed (`0.75x–2.5x`), sleep timer (`15–60 min` / End of Chapter), quick bookmarks, and `Space` shortcut.
- **Collections &amp; Multi-Select:** Color-coded collections, bulk select mode, and unified **Add to Existing / Create Collection** modal.
- **Duplicate Detector, Combine &amp; Uncombine:** Automatic duplicate grouping (ASIN/ISBN, normalized Title &amp; Author with runtime/narrator guards, identical file size &amp; duration), **Keep Best Audio** and **Merge Tracks** combine modes, persistent rescan suppression, automatic safety backups, and one-click **Uncombine**.
- **Android Companion Sync &amp; USB Manager:** Local Wi-Fi sync with automatic discovery and 6-digit Pairing PIN, saved paired devices, live app detection, plus USB (ADB/MTP) &amp; mounted folder transfers.
- **Themes, 6 Languages &amp; Packaging:** Dark/Light themes, offline localization (`en`, `pt`, `es`, `fr`, `de`, `it` with country flags), JSON library backup/restore, and Windows Setup + Portable `.exe` builds.
