# DualFlip Cam

[![Platform](https://img.shields.io/badge/Platform-Android%208.1%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![CameraX](https://img.shields.io/badge/CameraX-1.5.2-3B82F6)](https://developer.android.com/media/camera/camerax)
[![Media3](https://img.shields.io/badge/Media3%20ExoPlayer-1.5.1-0B57D0)](https://developer.android.com/media/media3)
[![APK Size](https://img.shields.io/badge/Release%20APK-40.4%20MB-E53935)](https://github.com/Aarav-Ahuja-9/DualFlip-Cam/releases/latest)

**DualFlip Cam** is a native Android portrait video recording and playback studio engineered with **Kotlin**, **CameraX 1.5.2**, **AndroidX Media3 ExoPlayer 1.5.1**, **Material 3**, and **MediaStore**.

Designed to run smoothly on single-ISP hardware (such as the **Realme 5i / Qualcomm Snapdragon 665, Android 10** and older Android 8.1 devices), it enables seamless live switching between the rear and front cameras inside a single continuous `.mp4` recording—while automatically unlocking simultaneous **Dual View** (Corner PiP & 50/50 Split-Screen) on supported Android 11+ dual-ISP devices.

## Download Latest APK

**[Download DualFlipCam v1.3.0 (40.4 MB)](https://github.com/Aarav-Ahuja-9/DualFlip-Cam/releases/latest/download/DualFlipCam-v1.3.0.apk)**

- Optimized universal release build (`arm64-v8a` + `armeabi-v7a`, `minSdk = 27`, `targetSdk = 35`)
- Works on both **32-bit Android 8.1+** and **64-bit modern Android** phones
- R8-minified, resource-shrunk, ART Baseline Profile compiled

### What's New in v1.3.0
- **Android 8.1 Compatibility:** Added `armeabi-v7a` support, safe `Camera2CameraInfo` fallbacks for HAL1 / `LEGACY` devices, and automatic plain `bindToLifecycle(...)` retry when `UseCaseGroup`/`ViewPort` isn't supported.
- **Smart Rear Zoom (`0.5x` Ultra-Wide) & Clean Front View:** Shows **`0.5x`** automatically on the Rear camera only when an Ultra-Wide lens exists; hides zoom & lens clutter on the Front camera.
- **Clean Material 3 Quality Bottom Sheet:** Redesigned dark-mode resolution picker ordered Highest → Lowest with `30 FPS • X.X Mbps` info and an `ACTIVE` badge.

---

## Features

### Camera Recorder
- **Live Flip (Single-ISP):** Seamlessly switch between rear and front lenses mid-recording inside one continuous `.mp4` using CameraX persistent recording with a 500ms ISP safety debounce.
- **All-Camera Lens Selector:** Pick Rear Main, Ultra-Wide, Telephoto, Macro, Front Selfie, or External cameras directly.
- **Auto Dual View (Android 11+ Dual-ISP):** Automatically detects concurrent dual-camera hardware to unlock simultaneous **Corner PiP** and **50/50 Split-Screen** layouts with live camera swapping.
- **Pause / Resume Recording:** Pause between scenes while saving to a single continuous `.mp4` file.
- **Quality & Bitrate Tuning:** Clean bottom sheet picker from **4K UHD** down to **480p SD** (`720p • 30` default for smooth stability) with automatic hardware fallback.
- **Aspect Ratio Framing:** One-tap `9:16` / `3:4` / `1:1` / `16:9` selector with matching recorded output.
- **Audio & Live dB Meter:** Cycle **Internal Mic (`INT`)**, **External/Bluetooth Mic (`BT`)**, and **Muted (`MUTE`)** with a real-time decibel level meter.
- **Adaptive Lighting:** Rear hardware LED torch toggle; automatically switches to a bright white **Front Screen-Fill Light** on the selfie camera.
- **Pro Viewfinder Helpers:** 3×3 rule-of-thirds & leveling crosshair, countdown timer (`OFF / 3s / 5s / 10s`), tap-to-focus reticle + vertical EV exposure slider, pinch-to-zoom + smart `0.5x / 1.0x / 2.0x / 4.0x` pills, pulsing live timer/size/lens badge, and screen wake lock.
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
