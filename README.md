# DualFlip Cam

[![Platform](https://img.shields.io/badge/Platform-Android%208.1%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![CameraX](https://img.shields.io/badge/CameraX-1.5.2-3B82F6)](https://developer.android.com/media/camera/camerax)
[![Media3](https://img.shields.io/badge/Media3%20ExoPlayer-1.5.1-0B57D0)](https://developer.android.com/media/media3)
[![APK Size](https://img.shields.io/badge/Release%20APK-3.97%20MB-E53935)](https://github.com/Aarav-Ahuja-9/DualFlip-Cam/releases/latest)

**DualFlip Cam** is a native Android portrait video recording and playback studio engineered with **Kotlin**, **CameraX 1.5.2**, **AndroidX Media3 ExoPlayer 1.5.1**, **Material 3**, and **MediaStore**.

Designed to run smoothly on single-ISP hardware (such as the **Realme 5i / Qualcomm Snapdragon 665, Android 10**), it enables seamless live switching between the rear and front cameras inside a single continuous `.mp4` recording—while automatically unlocking simultaneous **Dual View** (Corner PiP & 50/50 Split-Screen) on supported Android 11+ dual-ISP devices.

> **Note:** This public repository hosts the project overview and official APK release for portfolio preview. Source code is kept private.

## Download Latest APK

**[Download DualFlipCam v1.1.0 (3.97 MB)](https://github.com/Aarav-Ahuja-9/DualFlip-Cam/releases/latest/download/DualFlipCam-v1.1.0.apk)**

- Optimized release build (`minSdk = 27`, `targetSdk = 35`, Android 8.1+, 32-bit & 64-bit)
- R8-minified, resource-shrunk, ART Baseline Profile compiled
- Install directly on any Android 8.1+ device (enable "Install unknown apps" if prompted)

### What's New in v1.1.0
- **Safe-Area Insets Fix:** Proper `WindowInsets` padding so controls never overlap the notification bar, display cutout, or navigation/home buttons on any Android device (including Android 15 edge-to-edge).
- **Dynamic Quality Picker (Highest → Lowest):** Queries hardware-supported video qualities per lens (`4K UHD`, `1080p`, `720p`, `480p`, `Highest`, `Lowest`).
- **Aspect Ratio Selector:** Switch live between `9:16`, `3:4`, `1:1`, and `16:9`.

---

## Features

### Camera Recorder
- **Live Flip (Single-ISP):** Seamlessly switch between rear and front lenses mid-recording inside one continuous `.mp4` using CameraX persistent recording with a 500ms ISP safety debounce.
- **Auto Dual View (Android 11+ Dual-ISP):** Automatically detects concurrent dual-camera hardware to unlock simultaneous **Corner PiP** and **50/50 Split-Screen** layouts with live camera swapping.
- **Pause / Resume Recording:** Pause between scenes while saving to a single continuous `.mp4` file.
- **Quality & Bitrate Tuning:** Dynamic per-lens picker from **4K UHD** down to **Lowest** (`720p • 30` default for smooth stability) with automatic hardware fallback.
- **Aspect Ratio Framing:** One-tap `9:16` / `3:4` / `1:1` / `16:9` selector.
- **Audio & Live dB Meter:** Cycle **Internal Mic (`INT`)**, **External/Bluetooth Mic (`BT`)**, and **Muted (`MUTE`)** with a real-time decibel level meter.
- **Adaptive Lighting:** Rear hardware LED torch toggle; automatically switches to a bright white **Front Screen-Fill Light** on the selfie camera.
- **Pro Viewfinder Helpers:** 3×3 rule-of-thirds & leveling crosshair, countdown timer (`OFF / 3s / 5s / 10s`), tap-to-focus reticle + vertical EV exposure slider, pinch-to-zoom + `1.0x / 2.0x / 4.0x` quick pills, pulsing live timer/size/lens badge, and screen wake lock.
- **Scoped Storage:** Saves `.mp4` videos directly to `DCIM/Camera/` via `MediaStore`.

### In-App Video Studio & Gallery
- **Media3 ExoPlayer Studio:** Smooth playback with a ~60fps scrubber, live `MM:SS / MM:SS` timestamps, and auto-hiding controls.
- **Gestures & Transport:** Double-tap left/right to seek `±5s` with feedback badge, `-5s / +5s` quick-seek buttons, playback speed selector (`0.5x`, `1.0x`, `1.25x`, `1.5x`, `2.0x`), loop toggle, mute + vertical volume bar, and Fit/Zoom toggle.
- **Recordings Gallery & File Management:** 2-column portrait gallery grid, horizontal clip switcher strip, **Video Info (`i`)** metadata inspector, **Rename**, **Share**, and **Delete**.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin `2.1.20` |
| Camera Engine | Jetpack CameraX `1.5.2` |
| Video Player | AndroidX Media3 ExoPlayer `1.5.1` |
| UI & Design | Material 3 Dark Theme (`#0B0D11`, `#161B22`, `#3B82F6`, `#E53935`), ViewBinding |
| Async & Storage | Kotlin Coroutines `1.9.0`, `MediaStore` Scoped Storage |
| Optimization | R8 Minification, Resource Shrinking, ART Baseline Profile |
