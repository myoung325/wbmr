# Web-Based Media Recorder

A lightweight, zero-dependency, **100% client-side** web application and Progressive Web App (PWA) for recording webcam video, desktop/screen captures, and microphone audio—or reviewing local audio and video files—directly in your browser.

## Features

- **100% Local & Private:** Uses native browser `MediaRecorder`, `getUserMedia`, and `getDisplayMedia` APIs. No video, audio, or telemetry is ever uploaded to a remote server.
- **Three Capture Modes:**
  - **Camera + Microphone:** Live mirrored webcam preview with unmirrored recording output.
  - **Desktop / Screen + Microphone:** Capture an entire screen, application window, or browser tab with optional microphone narration and system/tab audio.
  - **Microphone Only (Audio):** Pure audio capture with automatic fallback when no camera is attached.
- **Live Audio Level Meter & Resolution Readout:** Real-time Web Audio API (`AnalyserNode`) microphone level indicator alongside a live status badge displaying the active quality preset and actual captured dimensions (e.g., `High (Native) • 1920×1200`).
- **Recording Quality & Countdown Settings:**
  - **Video Presets:** Defaults to **High — Native Resolution (8 Mbps)** for crisp desktop text and tutorials (1080p for webcams), plus **Medium — Scale to 720p (2.5 Mbps)** and **Low — Scale to 480p (1 Mbps)**. Scaled screen presets constrain height only so non-16:9 displays (such as 16:10, 3:2, and ultrawide monitors) scale proportionally without distortion, and quality changes apply live without needing to re-select your screen.
  - **Audio Bitrate Presets:** **High (192 kbps)**, **Medium (128 kbps)**, and **Low (64 kbps)**.
  - **Optional Video Start Countdown:** Toggleable **3-2-1-Go** visual overlay and retro Web Audio API tone sequence (three lower tones followed by a higher "go" tone) for camera and screen recordings, complete with a **Cancel** button (`Esc` key supported) and a brief quiet buffer before recording begins to prevent mic bleed. Automatically skipped in audio-only mode.
- **Interactive Audio Waveform & Video Playback:**
  - **Zoomable Audio Waveform:** High-precision `1px` bar waveform visualizer with `1x`–`16x` zoom controls, scroll-wheel zoom, click-to-seek, drag-to-pan, and a **Center** playhead-follow toggle.
  - **Local File Playback (Load):** Open existing audio or video files (`.webm`, `.mp4`, `.mov`, `.mkv`, `.mp3`, `.wav`, `.m4a`, `.ogg`) directly from your device for waveform inspection or fullscreen video playback.
- **Custom File Naming & Unsaved Recording Safeguards:**
  - Pre-filled local date/timestamp filenames (`{mode}-YYYY-MM-DD-HH-MM-SS`) with an inline rename bar and automatic filename sanitization.
  - Built-in confirmation prompt before starting a new recording, loading an external file, or closing the browser tab if the latest recording hasn't been downloaded yet.
- **Optional Offline PWA:** Includes `manifest.json` and `sw.js` for one-click installation and offline use on ChromeOS, Windows, macOS, and Linux.

## Quick Start

1. **Standalone Local Use:** Open `index.html` directly in a modern Chromium-based browser (Chrome, Edge, Brave, Arc) or Firefox/Safari.
2. **Host as an Installable PWA:** Serve the repository files (`index.html`, `manifest.json`, `sw.js`) over `https://` (such as GitHub Pages, Cloudflare Pages, or Netlify) or `http://localhost`, then click **Install App** in the top-right corner or browser address bar.

## Project Structure

```text
├── index.html      # Complete self-contained UI, styles, waveform renderer, and recording logic
├── manifest.json   # PWA web app manifest with embedded vector icon
├── sw.js           # Service worker for offline caching
├── README.md       # Project overview and usage documentation
├── PRIVACY.md      # Local-only data handling disclosure
└── LICENSE         # MIT License
```

## Acknowledgments

Developed by Mike Young for the **DeForest Area School District** using **Gemini Hydrogen**.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
