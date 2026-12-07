<p align="center">
  <img src="docs/images/suki-dubber-logo.png" alt="Suki-Dubber" width="120">
</p>

<h1 align="center">Suki-Dubber</h1>

<p align="center">
  <strong>Automated Multi-Platform Channel Scanner, Video Downloader &amp; AI Dubbing Suite (Douyin, TikTok, YouTube, Facebook Reels, Bilibili, Weibo, Hongguo).</strong>
</p>

<table align="center">
  <tr>
    <td align="center" width="260">
      <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10/11"><br>
      <strong>Suki-Dubber for Windows</strong><br>
      <sub>64-bit · EXE Installer</sub><br><br>
      <a href="https://github.com/suki-app/suki-dubber-doc/releases/download/v1.0.0/Suki-Dubber-Setup-v1.0.0.exe"><img src="https://img.shields.io/badge/DOWNLOAD-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Download Suki-Dubber for Windows"></a>
    </td>
    <td align="center" width="260">
      <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-10B981?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon"><br>
      <strong>Suki-Dubber for Mac</strong><br>
      <sub>M1 · M2 · M3 · M4</sub><br><br>
      <a href="https://github.com/suki-app/suki-dubber-doc/releases/download/v1.0.0/Suki-Dubber-macOS-_v1.0.0_arm64.dmg"><img src="https://img.shields.io/badge/DOWNLOAD-10B981?style=for-the-badge&logo=apple&logoColor=white" alt="Download Suki-Dubber for Apple Silicon"></a>
    </td>
    <td align="center" width="260">
      <img src="https://img.shields.io/badge/macOS-Intel-5B5BD6?style=flat-square&logo=intel&logoColor=white" alt="macOS Intel"><br>
      <strong>Suki-Dubber for Mac</strong><br>
      <sub>Intel · x86_64</sub><br><br>
      <img src="https://img.shields.io/badge/DEMO-COMING_SOON-6B7280?style=for-the-badge&logo=intel&logoColor=white" alt="Intel build coming soon">
    </td>
  </tr>
</table>

<p align="center">
  <a href="README.md">Tiếng Việt</a>
  ·
  <a href="https://github.com/suki-app/suki-dubber-doc/releases/latest">Latest Release</a>
  ·
  <a href="#installation--activation">Installation &amp; Activation</a>
  ·
  <a href="#how-to-use">How to Use</a>
  ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

> Current version: **Suki-Dubber 1.0.0**. Suki-Dubber is an **official free** desktop application for Windows and macOS (resale strictly prohibited), automating channel scanning, high-resolution video downloads, translation, and expressive AI dubbing.

---

## Overview

**Suki-Dubber** automates the end-to-end workflow of translating foreign-language videos (Chinese, English, Korean, Japanese...) into Vietnamese with natural AI voices while preserving original video quality and background music (BGM). It supports both **Light / Dark themes** and **Grid / List views**.

### Supported Platforms & Core Features

- 🌍 **7 Online Platforms + Local Offline Videos:**
  - **YouTube** (Videos, Shorts, Channel scanning)
  - **TikTok** (Watermark-free downloads, channel scanning & built-in verification browser)
  - **Douyin (抖音)** (Original stream extraction, `sec_uid` channel scanning & interactive login/CAPTCHA browser)
  - **Facebook Reels** (Single Reel downloads & built-in browser Reels listing scanner)
  - **Bilibili** (Channel scanning with automatic `412` retry, 1080p downloads & built-in login browser with persistent cookie export)
  - **Weibo** (Channel scanning & long-form video downloads)
  - **Hongguo (红果短剧)** (Public episode playlist scanning & public MP4 episode downloads)
  - **Local Video Folders** (`.mp4`, `.mov`, `.mkv`)
- 🔎 **Batch Channel Scanning:** Paste a channel/profile URL, pick video count and sort order (**Latest** or **Most Viewed**), and preview items before processing.
- 🏷️ **Automatic Video Title Translation:** Foreign video titles on Grid cards and Table rows are automatically translated into Vietnamese for easy browsing (hover to view the original title).
- ⚡ **2-Stage Producer-Consumer Architecture:** Concurrent network downloads ➔ FIFO queued multi-threaded AI dubbing with smooth real-time progress (`0% → 100%`).
- 🎙️ **Accurate Speech-to-Text (OpenAI Whisper):** Auto-detects language and millisecond timestamps. Automatically flags music-only clips as `No Speech`.
- 🌐 **Flexible Translation (Free or Gemini AI):**
  - Works out of the box with **100% free Google Translate** (no API key required).
  - Optional **Google Gemini API Key** (`gemini-2.5-flash` / `gemini-2.0-flash`) with a direct link to Google AI Studio inside Settings for more natural, context-aware dubbing scripts.
- 🔊 **Natural AI Voices & Time-Stretching (Edge-TTS):** Expressive voices (*Hoài My*, *Nam Minh*, *Google*...), customizable Pitch & Speed, automatic retry/fallback to prevent dropped lines, automatic time-stretching, and original BGM preservation.
- 🖥️ **Flexible Workspace:** Quick **Grid / List view** toggle, collapsible sidebar, **Retry Failed**, **Run Selected**, built-in video player with external player/folder shortcuts, quick access to **SukiMail** & **SukiFlow**, and a 4-tier VietQR **Donate** dialog.

<p align="center">
  <img src="docs/images/main-ui.png" alt="Suki-Dubber Main UI (Grid View)" width="100%">
</p>

---

## Installation & Activation

### System Requirements

| Platform | Recommended Version | Package |
|---|---|---|
| Windows | Windows 10/11 64-bit | `Suki-Dubber-Setup-v1.0.0.exe` |
| macOS Apple Silicon | macOS 12 (Monterey) or later | `SukiDubber_macOS_v1.0.0_arm64.dmg` |
| macOS Intel | macOS 12 or later | Coming Soon |

> Official installers bundle **static FFmpeg 7.0**, **Whisper**, **yt-dlp**, and all runtime dependencies. No Python or FFmpeg setup is required.

### Windows Installation

1. Click **Download for Windows** to get `Suki-Dubber-Setup-v1.0.0.exe`.
2. Run the installer and follow the setup wizard.
3. Launch **Suki-Dubber** from the Start Menu or Desktop shortcut.
4. *Note:* If Windows SmartScreen appears, click **More info** → **Run anyway**.

### macOS Installation

1. Download `SukiDubber_macOS_v1.0.0_arm64.dmg`.
2. Open the DMG and drag **Suki-Dubber.app** into **Applications** (a quick guide `Huong_Dan_Cai_Dat.txt` is included inside the DMG).
3. On first launch, right-click the app and select **Open** → **Open**.
4. If macOS Gatekeeper blocks the app, open Terminal and run:
   ```bash
   xattr -cr "/Applications/Suki-Dubber.app"
   ```

### Free Machine-Bound License Activation

To prevent unauthorized resale of this free software, Suki-Dubber uses an **offline Ed25519 machine-bound activation key** (one-time activation):

1. On first launch, the **Activate Suki-Dubber** dialog displays your **Machine ID** (`SUKI-XXXX-XXXX-XXXX`).
2. Click **Copy Machine ID** and send it to the author to receive your free **Activation Key**.
3. Paste the key (`SUKI1.xxxx.yyyy`) into the activation field and click **Activate & Open App**.
4. Subsequent launches open directly into the main workspace offline.

---

## How to Use

1. **Add Videos (3 Modes):**
   - **From Channel:** Paste a channel/profile link (YouTube, TikTok, Douyin `MS4wLjAB...`, Facebook Reels, Bilibili, Weibo, Hongguo), choose count & sort order, and click **Scan**.
   - **From Links:** Paste one or multiple direct video URLs (one per line).
   - **Local Videos:** Select a local folder containing `.mp4`, `.mov`, or `.mkv` files.
2. **Configure Dubbing & Settings:** Choose save mode, output directory, Vietnamese voice actor, source language, pitch, speed, and BGM preservation. Optionally enter a **Google Gemini API Key** (direct link to `aistudio.google.com/apikey` inside Settings) or configure browser cookies.
3. **Track Progress & Switch Views:** Toggle between **Grid View** and **List View** next to **Retry Failed** / **Run Selected**. Built-in login browsers open automatically when Bilibili, Douyin, Facebook Reels, or TikTok require verification.
4. **Preview & Export:** Click **Play** on any downloaded or dubbed item to watch immediately in the built-in player, or click the folder icon to open the output file.

<p align="center">
  <img src="docs/images/channel-douyin.png" alt="Douyin Channel Scan & Batch Dubbing" width="100%">
</p>

<p align="center">
  <img src="docs/images/channel-weibo.png" alt="Weibo Channel Scan & Auto-Translated Titles" width="100%">
</p>

<p align="center">
  <img src="docs/images/video-player.png" alt="Built-in Video Player Preview" width="85%">
</p>

---

## Privacy & Security

- **100% On-Device Processing:** Whisper speech recognition, FFmpeg audio/video mixing, and Ed25519 license verification run completely locally on your machine.
- **Local Credential Storage:** Optional Gemini API keys, license keys, and built-in browser session cookies are stored locally (`QSettings` / `~/.suki_dubber/`) and never uploaded to third-party servers.
- **Native Core Protection:** Core processing and licensing modules are compiled into native platform binaries.

---

## Troubleshooting

- **Bilibili `403` / `412`:** The app automatically retries transient `412` blocks and opens a built-in Bilibili login browser when authentication (`SESSDATA`) is needed, saving cookies for future 1080p downloads.
- **Douyin Channel Links:** Use the full profile URL containing `sec_uid` (`https://www.douyin.com/user/MS4wLjAB...`). Complete QR login or CAPTCHA inside the built-in browser if prompted.
- **No Speech / Photo Slideshows:** Image-only TikTok slideshows or silent Reels without human speech are automatically detected and skipped from dubbing.
- **macOS Gatekeeper warning:** Run `xattr -cr "/Applications/Suki-Dubber.app"` in Terminal and reopen the app.

---

<p align="center">
  Crafted with care by <strong>SukiFlow / Suki-Dubber Team</strong> 🐿️<br>
  Ecosystem: <a href="https://github.com/suki-app/sukimail-doc">SukiMail</a> · <a href="https://github.com/suki-app/sukiflow-doc">SukiFlow</a>
</p>
