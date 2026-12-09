# Web-Based Media Recorder

A lightweight, zero-dependency, **100% client-side** web application and Progressive Web App (PWA) for recording webcam video, desktop/screen captures, and microphone audio directly in your browser.

## Features

- **100% Local & Private:** Uses native browser `MediaRecorder`, `getUserMedia`, and `getDisplayMedia` APIs. No video, audio, or telemetry is ever uploaded to a remote server.
- **Three Capture Modes:**
  - **Camera + Microphone:** Live mirrored webcam preview with unmirrored recording output.
  - **Desktop / Screen + Microphone:** Capture an entire screen, application window, or browser tab with optional microphone narration and system/tab audio.
  - **Microphone Only (Audio):** Pure audio capture with automatic fallback when no camera is attached.
- **Live Audio Level Meter:** Real-time Web Audio API (`AnalyserNode`) microphone level indicator.
- **Recording Quality & Cursor Settings:**
  - Video presets: **High (1080p • 8 Mbps)**, **Standard (720p • 2.5 Mbps)**, and **Data Saver (480p • 1 Mbps)**.
  - Audio bitrate presets: **192 kbps**, **128 kbps**, and **64 kbps**.
  - Desktop cursor visibility toggle (**Always Visible** or **Hidden**).
- **In-Browser Review & Fullscreen Playback:** Review recordings immediately with live preview hidden, toggle fullscreen playback, and download timestamped `.webm` or `.mp4`/`.m4a` files locally.
- **Optional Offline PWA:** Includes `manifest.json` and `sw.js` for one-click installation and offline use on ChromeOS, Windows, macOS, and Linux.

## Quick Start

1. **Standalone Local Use:** Open `index.html` directly in a modern Chromium-based browser (Chrome, Edge, Brave, Arc) or Firefox/Safari.
2. **Host as an Installable PWA:** Serve the repository files (`index.html`, `manifest.json`, `sw.js`) over `https://` (such as GitHub Pages, Cloudflare Pages, or Netlify) or `http://localhost`, then click **Install App** in the top-right corner or browser address bar.

## Project Structure

```text
├── index.html      # Complete self-contained UI, styles, and recording logic
├── manifest.json   # PWA web app manifest with embedded vector icon
├── sw.js           # Service worker for offline caching
├── PRIVACY.md      # Local-only data handling disclosure
└── LICENSE         # MIT License
```

## Acknowledgments

Developed by Mike Young for the **DeForest Area School District** using **Gemini Hydrogen**.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
