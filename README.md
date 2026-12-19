# 🛡️ ZIPHADES — BLACK OPS EDITION
### 📦 Archive Research & Security Workstation

**🖥️ Windows 10/11 x64 · 🚀 Standalone portable executable · 🐍 No Python required**

---

## ⬇️ Download & Run

1. 📥 Download **`ZIPHADES-1.0.0-win64.zip`** from the Assets section below.
2. 📂 Extract the archive anywhere on your PC.
3. ⚡ Double-click **`ZIPHADES.exe`** — done!

> 💡 **Offline-first:** No internet connection required. No telemetry. No registration. No installer needed.
> ⚠️ *If Windows Defender warns on first launch, click **"More info → Run anyway"** — this is a known PyInstaller false positive.*

---

## 🎯 What is ZIPHADES?

A free, open-source, offline-first workstation for:

- 🏗️ **Synthetic ZIP generation** with precise size + compression control
- 🔍 **Metadata-only archive inspection** (zero extraction)
- 🛡️ **Defensive ZIP-bomb detection** with evidence-based findings
- 🧪 **Non-extracting extraction simulation**
- 📜 **Persistent SQLite history** with export
- 📂 **Output path management** with disk-space checks

---

## 🧩 Modules

| 🛠️ Module | 🎯 Purpose |
|:---|:---|
| 🏗️ **Forge** | Generate synthetic ZIP archives with controlled size, structure, and compression |
| 🔍 **Analyzer** | Inspect archive metadata without extraction — drag & drop supported |
| 🛡️ **Detector** | Rule-based security scanning (ratio, traversal, symlinks, duplicates) |
| 🧪 **Simulator** | Estimate extraction outcomes without writing to disk |
| 📜 **History** | Persistent operation log — search, filter, export CSV/JSON |
| 📂 **Locations** | Output-path manager with favorites + free-space checks |
| 💻 **Console** | Live activity log with filtering and export |
| ⚙️ **Configuration** | Categorized settings, backup, export/import |

---

## ✨ Highlights

- 🎯 **Size control from bytes to yottabytes** (B → KB → MB → GB → TB → PB → EB → ZB → YB)
- 🗜️ **4 compression methods:** Stored, Deflate, BZIP2, LZMA
- 🧱 **ZIP64 support** for >4 GB archives
- 🎨 **BLACK OPS interface** — dense, technical, amber-on-black
- ⚡ **Background workers** — GUI stays responsive during long operations
- 🔒 **Safety limits enforced** — output size, expanded size, file count, individual size, processing time
- 🧾 **Evidence-based findings** — every detection includes severity, rule ID, measurements, and recommendation
- 🚫 **Never auto-extracts** — treats every imported archive as untrusted input
- 💾 **Everything persists** — history, settings, profiles, window position

---

## ⌨️ Keyboard Shortcuts

| ⌨️ Key | ⚡ Action |
|:---:|:---|
| `Ctrl + N` | 🏗️ Jump to Forge |
| `Ctrl + O` | 🔍 Jump to Analyzer |
| `Ctrl + H` | 📜 Jump to History |
| `Ctrl + L` | 💻 Toggle console |
| `Ctrl + ,` | ⚙️ Open Configuration |
| `F5` | 🔄 Refresh current module |
| `Esc` | ❌ Close active dialog |

---

## 📋 System Requirements

- 🪟 **OS:** Windows 10 or Windows 11 (64-bit)
- 💾 **RAM:** 4 GB minimum
- 💽 **Disk:** ~250 MB for the bundle
- 🐍 **Python:** Not required — fully bundled
- 🌐 **Internet:** Not required — works completely offline

---

## 🛡️ Security Notice

ZIPHADES treats every imported archive as **untrusted input**:

- 🚫 Never extracts archives automatically
- 🚫 Never executes archive contents
- 🚫 Never stores passwords or credentials
- ✅ Enforces configurable safety limits on every operation
- ✅ Flags path traversal, symlinks, extreme ratios, and metadata anomalies
- ✅ Uses atomic output writes (temp file + rename)
- ✅ Cleans up partial output on cancellation

---

## 📜 License

**MIT License** — free to use, modify, and distribute. See `LICENSE` in the repository root.

---

## 🐛 Found a bug? Have an idea?

👉 Open an issue on the repository — feedback is welcome!

---

<p align="center">
  <b>🛡️ ZIPHADES — BLACK OPS EDITION 🛡️</b><br>
  <i>Built for researchers, defenders, and archivists.</i><br>
  <b>⚡ Offline. Compact. Precise. Safe. ⚡</b>
</p>
