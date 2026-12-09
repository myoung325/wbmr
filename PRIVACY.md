# Privacy Policy

**Effective Date:** December 9, 2026

## Overview

**Web-Based Media Recorder** is designed from the ground up as a local-first, client-side utility. Your recordings belong exclusively to you and never leave your device.

## Data Collection & Processing

- **Zero Remote Uploads:** All audio, video, and screen recordings are captured, encoded, and stored strictly in your browser's local memory (`Blob` and `URL.createObjectURL`) until you download them to your local file system or close/refresh the page.
- **No Servers or Databases:** This project has no backend server, cloud storage, user accounts, or external APIs receiving media streams.
- **No Analytics or Tracking:** This application does not use cookies, tracking pixels, fingerprinting, or third-party telemetry scripts.

## Browser Permissions

The application requests access to the following browser APIs solely when initiated by you:

- **Camera (`getUserMedia`):** Used to display the live webcam preview and record video locally.
- **Microphone (`getUserMedia`):** Used to render the real-time audio level meter and record audio locally.
- **Screen / Display Capture (`getDisplayMedia`):** Used when you explicitly select Desktop/Screen mode to capture a screen, window, or browser tab locally.

## Offline Storage (PWA)

If installed as a Progressive Web App, the included Service Worker (`sw.js`) caches only the static application files (`index.html` and `manifest.json`) in your browser's Cache Storage so the app can launch offline. No recorded media is written to the Service Worker cache.
