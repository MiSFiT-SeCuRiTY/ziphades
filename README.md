<div align="center">
<img width="1500" height="700" alt="gpt-image-2 5-sunburst_Create_a_wide_1280x640_GitHub_social_preview_banner_in_a_dark_technical_Black_Op-0" src="https://github.com/user-attachments/assets/bd7e80dc-cb2a-4395-aebb-01cb0dcda14c" />

# 🛡️ ZIPHADES — BLACK OPS EDITION
### 📦 Archive Research & Security Workstation

**🖥️ Windows 10/11 x64 · 🚀 Portable Executable · 🐍 No Python Required**

[![Download](https://img.shields.io/badge/⬇️_Download-v1.0.0_Release-E59A32?style=for-the-badge&logo=github)](https://github.com/MiSFiT-SeCuRiTY/ziphades/releases/tag/v1.0.0)
[![License](https://img.shields.io/badge/License-MIT-71C995?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows_64--bit-151B1E?style=for-the-badge&logo=windows)](https://github.com/MiSFiT-SeCuRiTY/ziphades/releases/tag/v1.0.0)

</div>

---

## ⚡ Quick Start

1. 📥 Go to **[v1.0.0 Release](https://github.com/MiSFiT-SeCuRiTY/ziphades/releases/tag/v1.0.0)** and download **`ZIPHADES-1.0.0-win64.zip`**
2. 📂 Extract the archive anywhere on your PC
3. 🚀 Double-click **`ZIPHADES.exe`** — you're in!

> 💡 **100% Offline** · No internet · No telemetry · No registration · No installer  
> ⚠️ *If Windows Defender / SmartScreen warns on first run (known PyInstaller false positive), click **More info → Run anyway**.*


---

## 🎥 Tutorial (Tap to play on YouTube)
<p align="center">
  <a href="https://www.youtube.com/watch?v=BmZ4K3iPJMw">
    <img src="https://img.youtube.com/vi/BmZ4K3iPJMw/maxresdefault.jpg" width="800" alt="SaveSweep Tutorial">
  </a>
</p>

---

## 🎯 What is ZIPHADES?

A free, open-source, offline-first workstation for controlled archive generation, metadata analysis, defensive ZIP-bomb detection, and non-extracting extraction simulation.

Built for **security researchers, defenders, and archivists** who need precision tools without bloat.

---

## 🧩 Interface & Modules Overview

The application shell consists of:

- **Top Header** — App title, `BLACK OPS` badge, version, live engine status (`● READY / ● BUSY`)
- **Left Sidebar** — Switch between all 8 modules
- **Main Workspace** — The active module
- **Right Inspector** — Contextual details for selected operations, findings, or profile
- **Bottom Console** — Live structured log stream (`Ctrl+L` to toggle)
- **Bottom Status Bar** — Current module, progress bar, operation status

---

## 🏗️ 1. FORGE — Synthetic Archive Creation

Generate custom ZIP archives with complete control over size, structure, compression, and content.

### Target Size & Structure
| Option | What it does |
|:---|:---|
| **Target compressed size** (`B → YB`) | Desired final `.zip` size on disk. Uses an uncompressed padding entry to approach target (honest best-effort; exact bytes shown in Last Result). |
| **Target expanded size** (`B → YB`) | Desired uncompressed size on extraction. Overrides individual file size and divides evenly across `File count`. |
| **File count** | Number of entries (1 to 100,000). |
| **Individual file size** (`B → YB`) | Size of each file *before* compression (used when expanded target is `No target`). |
| **Folder count** | Distributes files into `folder_000/`, `folder_001/`, etc. |
| **Directory depth** | Nested path depth (1–8): `folder_000/d0/d1/file_00000.bin`. |
| **Content type** | `zeroes` (all `0x00`, maximum compression) · `text` (repeating ASCII, high compression) · `random` (incompressible, ~1:1) · `mixed` (half zeroes + half random). |

### Compression
| Option | What it does |
|:---|:---|
| **Method** | `ZIP Stored` (no compression, fastest) · `ZIP Deflate` (universal) · `ZIP BZIP2` (better on text) · `ZIP LZMA` (highest ratio, slowest). |
| **Level** | Compression effort `0–9` (ignored for Stored). `9` + `LZMA` + `zeroes` produces extreme ratios. |
| **Padding (random)** (`B → YB`) | Appends one stored uncompressed entry `__padding__.bin` of random bytes to fine-tune output size. |

### Output & Controls
| Option | What it does |
|:---|:---|
| **Directory** + `Browse…` | Destination folder. Preflighted for write permissions & free space. |
| **Filename (no .zip)** | Output base name (`.zip` auto-appended). Never silently overwrites — prompts to overwrite, auto-unique, or cancel. |
| **Generate Archive** | Runs generation in a background thread with atomic write (`.tmp` → rename), live progress, SQLite logging, and result dialog. |
| **Cancel** | Safely interrupts generation at file boundary; deletes `.tmp` file and logs `cancelled`. |
| **Save Profile** | Stores current config as a named reusable recipe in SQLite. |

### Estimate & Profiles
- **ESTIMATE panel** — Live preview of `expanded`, `compressed~`, `ratio~`, and `entries` before running.
- **PROFILES panel** — Load (double-click), Duplicate, Delete saved recipes.
- **LAST RESULT panel** — Shows true `path`, `actual_size` (bytes), `expanded_size`, `file_count`, `method`, and `duration`.

### 🛡️ Forge Safety Limits (enforced from Configuration → Safety)
- Max output size (default 5 GB) · Max expanded size (50 GB) · Max file count (100,000) · Max individual size (2 GB) · Max processing time (600 s).
- Disk-space preflight check before starting.

### Quick Forge Recipes
- **10 GB → ~100 KB Bomb (Research):** `Target expanded = 10 GB`, `File count = 10`, `Content = zeroes`, `Method = LZMA`, `Level = 9`.
- **Incompressible Benchmark:** `Content = random`, `Method = Stored`, `Level = 0`.
- **Nested Tree Test:** `File count = 100`, `Folder count = 10`, `Depth = 3`, `Content = text`.
- **ZIP64 Stress:** `Target expanded = 5 GB`, `Method = LZMA`, `Level = 9`.

---

## 🔍 2. ANALYZER — Archive Inspection

Metadata-only archive inspection — **never extracts anything**.

- **Open Archive…** button or **drag & drop** any `.zip` file.
- **Summary bar:** file name, file size, entry count, total compressed, total declared expanded, overall ratio, ZIP64 flag (`YES/no`).
- **Sortable & filterable entry table:**
  - `#` — Entry index
  - `Name` — Full internal path (path-traversal names highlighted in red)
  - `Compressed` — Compressed bytes
  - `Declared` — Declared uncompressed bytes
  - `Ratio` — Per-entry ratio (amber ≥100, red ≥1000)
  - `Method` — Compression method per entry
  - `Flags` — `SYMLINK`, `TRAVERSAL`, `DIR`
  - `Modified` — ZIP timestamp
- **Filter box:** Instant search across entry names.

---

## 🛡️ 3. DETECTOR — Defensive Scanning

Rule-based archive security scanner producing **evidence-based findings**.

- **Scan Archive…** button or **drag & drop** `.zip`.
- **Severity filter:** `ALL`, `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`.
- **Summary counter:** Total findings and per-severity breakdown.
- **Findings table:** `Severity`, `Rule`, `Finding`, `Entry`, `Measurements`.
- **Detail panel (bottom) & Inspector:** Full explanation, affected entry, supporting measurements, and recommended defensive action.

### Built-in Detection Rules
| Rule ID | Severity | Triggers When |
|:---|:---|:---|
| `ZIP-RATIO-CRIT` | 🔴 Critical | Overall archive ratio ≥ `safety.ratio_critical` (default 1000:1) |
| `ZIP-RATIO-HIGH` | 🟠 High | Overall archive ratio ≥ `safety.ratio_high` (default 100:1) |
| `ZIP-EXPAND-LIMIT` | 🟠 High | Declared total expanded > `safety.max_expanded_size` |
| `ZIP-ENTRY-COUNT` | 🟠 High | Entry count > `safety.max_file_count` |
| `ZIP-ENTRY-RATIO-CRIT` | 🔴 Critical | Any single entry ratio ≥ critical threshold |
| `ZIP-ENTRY-RATIO-HIGH` | 🟡 Medium | Any single entry ratio ≥ high threshold |
| `ZIP-PATH-TRAVERSAL` | 🟠 High | Entry path contains `..` segments or starts with `/` |
| `ZIP-SYMLINK` | 🟡 Medium | Entry has Unix symlink mode bits (`S_IFLNK`) |
| `ZIP-NESTED-ARCHIVE` | 🔵 Info | Entry extension matches archive (`.zip`, `.tar`, `.7z`, `.rar`, `.jar`, etc.) |
| `ZIP-DUPLICATE-ENTRY` | 🟡 Medium | Same entry name appears more than once |

> All findings are saved to SQLite under a synthetic `detect` operation record.

---

## 🧪 4. SIMULATOR — Extraction Estimation

Calculate hypothetical extraction outcomes **without writing any archive contents to disk**.

- **Select Archive…** button or **drag & drop**.
- **Hypothetical Policy Group:**
  - **Max total output** (`B → YB`, default: settings) — total expanded limit
  - **Max individual size** (`B → YB`, default: settings) — per-file limit
  - **Max entry count** (default: settings) — entry count limit
  - **Max nesting depth** (1–10) — nesting allowance
  - **Max processing time** (seconds, 1–3600)
- **Run Simulation** → outputs:
  - Total declared bytes · Entry count · Max individual file · Max entry ratio · Overall ratio · Storage required · Nested archive indicators
  - **VIOLATIONS** section listing every policy limit breached (or `NO POLICY VIOLATIONS`).

---

## 📜 5. HISTORY — Persistent Operation Log

SQLite-backed log of every Forge, Detect, and future operation.

- **Search box** — filter by filename or destination.
- **Filters:** Status (`ALL / success / failed / cancelled`) · Type (`ALL / forge / analyze / detect / simulate`).
- **Toolbar actions:** Refresh · **Export CSV** · **Export JSON** · **Delete Selected** · **Clear All**.
- **Table columns:** Date · Type · Filename · Status (color-coded) · Actual Size · Method · Files · Duration.
- **Double-click a row** → opens destination folder in File Explorer.
- **Detail panel (bottom):** Full record including `id`, `requested_size`, `actual_size`, `error_message` (if failed), `destination`, etc.
- **Persistence:** Never auto-deleted when output files are removed; missing files handled gracefully.

---

## 📂 6. LOCATIONS — Output Path Manager

Manage default output directory and favorite/recent folders.

- **Default Output Directory** group:
  - Path text field + `Browse…` picker
  - `Set Default` — validates writability, saves to settings, marks favorite
  - `Restore` — resets to factory default path (`~/ZIPHADES_Output`)
  - `Open` — launches OS file explorer
  - Live status line: free disk space, writable (`YES/NO`), exists (`YES/NO`)
- **Saved Locations** list:
  - Shows `★` favorites at top, then recently used
  - Double-click a row → sets as default
  - Buttons: `Add Current…` · `Toggle Favorite` · `Use as Default` · `Open` · `Remove`

---

## 💻 7. CONSOLE — Live Activity Log

Real-time structured log panel (toggle with `Ctrl+L`).

- **Columns rendered:** timestamp · level (color-coded) · `[module]` · operation ID · message
- **Filter box** — live substring match across module, op ID, and message
- **Level dropdown:** `ALL`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`
- **Auto-scroll** checkbox (on by default)
- **Copy** — copies selection (or all) to clipboard
- **Export** — saves visible lines to `.log` file
- **Clear** — clears visible console (does not delete persistent rotating log file)
- **Persistent file logs:** written to `%APPDATA%\ZIPHADES\logs\ziphades.log` with rotation (`rotate_mb`, `backups`).

---

## ⚙️ 8. CONFIGURATION — 7 Categorized Tabs

Every setting persists immediately to `%APPDATA%\ZIPHADES\settings.json`. Auto-saves when switching modules, or click **Save Settings**.

| Tab | Options |
|:---|:---|
| 🎨 **Appearance** | `Accent color` (hex, default `#E59A32`) · `Font size` (8–20) · `Compact density` |
| 🪟 **Workspace** | Show `Sidebar` · Show `Inspector` · Show `Console` · `Default module` |
| 🏗️ **Generation** | Default `Method` (`stored/deflate/bzip2/lzma`) · Default `Level` (0–9) · Default `Units` (`B→YB`) |
| 📁 **Storage** | `Default output` path (+ Browse) · `Temp directory` · `Clean temporary files on exit` |
| 🛡️ **Safety** | `Max output size` · `Max expanded size` · `Max file count` · `Max individual size` · `Max processing time` · `Ratio high threshold` · `Ratio critical threshold` |
| 📝 **Logging** | `Log level` (`DEBUG/INFO/WARNING/ERROR`) · `Rotate at` (MB) · `Backup count` |
| 🛠️ **Advanced** | `Export Config` (JSON) · `Import Config` (JSON) · `Backup Database` (SQLite) · `Reset Settings` |

---

## 🎛️ Status Bar & Inspector

- **Status Bar** (bottom): current module name, animated progress bar during operations, last operation status (`success`/`failed`/`cancelled`).
- **Inspector** (right panel): shows contextual details for selected findings, entries, or operations without cluttering the main table.
- **Window state** (size, position, sidebar/inspector/console visibility, last module) is persisted across launches.

---

## ⌨️ Keyboard Shortcuts

| ⌨️ Key | ⚡ Action |
|:---:|:---|
| `Ctrl + N` | 🏗️ Forge |
| `Ctrl + O` | 🔍 Analyzer |
| `Ctrl + H` | 📜 History |
| `Ctrl + L` | 💻 Toggle console |
| `Ctrl + ,` | ⚙️ Configuration |
| `F5` | 🔄 Refresh current view |
| `Esc` | ❌ Close active dialog |

---

## 🛡️ Security First

ZIPHADES treats every imported archive as **untrusted input**:

- 🚫 Never extracts archives automatically
- 🚫 Never executes archive contents
- 🚫 Never stores passwords or credentials
- ✅ Enforces configurable safety limits
- ✅ Flags path traversal, symlinks, extreme ratios, metadata anomalies
- ✅ Atomic output writes + safe cleanup on cancellation

---

## 📋 Requirements

- 🪟 Windows 10 / 11 (64-bit)
- 💾 4 GB RAM
- 💽 ~250 MB free space
- 🐍 Python **not required** — fully bundled
- 🌐 Internet **not required** — fully offline

---

## 📜 License

**MIT License** — see [LICENSE](https://github.com/MiSFiT-SeCuRiTY/ziphades/blob/main/LICENSE) for details.

---

<div align="center">

**🛡️ ZIPHADES — BLACK OPS EDITION**  
*Built for researchers, defenders, and archivists.*  
**⚡ Offline · Compact · Precise · Safe ⚡**

[⬇️ Download Latest Release](https://github.com/MiSFiT-SeCuRiTY/ziphades/releases/tag/v1.0.0)

</div>
