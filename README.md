# Melomix

![Version](https://img.shields.io/badge/version-v2.0.4-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Audio Engine](https://img.shields.io/badge/Media3-ExoPlayer-11141B?style=flat-square)

**Melomix** is a calm, fast, daily-driver Android music player built with **Kotlin**, **Jetpack Compose**, and **Media3 (ExoPlayer)** — designed around an **Apple Music-inspired dark liquid-glass UI**, resilient multi-source playback, synchronized lyrics, and global radio.

> **Download Latest APK:** [GitHub Releases (`v2.0.4`)](https://github.com/naishal988/music_player_assets/releases)

---

## Highlights & Features

### Apple Music-Inspired Liquid Glass UI
- **Dark Smoked-Glass Surfaces:** Translucent dark panels with subtle hairline borders, high-contrast typography, and single-line navigation chips — completely free of generic Material You / Pixel styling.
- **Unified Monochrome `M` Branding:** Consistent minimalist identity across the app launcher, status bar capsule, media notifications, and home-screen widgets.
- **Liquid-Glass Home Widgets:** Custom dark glass widgets for *Now Playing*, *Listening Insights*, *Recently Played*, and compact transport controls with crisp circular/squircle buttons.

### Anti-Buffer Playback Engine
- **Multi-Source Failover Pipeline:** Automatically resolves playback in priority order — **Offline Download → Local Stream Cache → Healthy Online Sources** — ranked by real-time reliability and cooldown metrics.
- **Seek-Safe Recovery:** If a stream expires or stalls while scrubbing, Melomix saves your exact timestamp, switches to a healthy source, and resumes smoothly.
- **Proactive Prefetching:** Preloads upcoming tracks in the queue for near-instant transitions.

### Portrait-First Navigation + Landscape Full Player
- **Portrait-Locked Browse Tabs:** `Home`, `New`, `Radio`, `Library`, and `Search` stay cleanly locked to portrait for a distraction-free, one-handed experience.
- **Dedicated Landscape Player & Split Lyrics:** Rotate inside the Full Player for a split-screen view — clean artwork on the left, ordered playback controls on the right, and cover-derived ambient gradients.
- **Synced `.lrc` Lyrics Mode:** Toggle directly into the right-side synced lyrics canvas with auto-hiding utility controls that reveal on tap or hover.

### Offline Playback & Smart Storage
- **Offline `.mp3` Downloads:** Save tracks locally for uninterrupted playback without internet.
- **Synchronized `.lrc` Lyrics:** Real-time synced lyrics with a **12-hour automatic lyrics cache cleanup**.
- **Smart Remover:** Automatic cache cleanup to keep device storage lean.

### Global & Regional Radio
- **Country Picker:** Tune into live internet radio across **Global**, **India**, **UAE**, **USA**, and **UK** without pasting manual stream URLs.
- **Indian & Regional Language Coverage:** Browse stations across Hindi, Gujarati, Punjabi, Tamil, Telugu, Marathi, Kannada, Malayalam, Bengali, Odia, Assamese, and Urdu with live station artwork and metadata sync.

### Seamless In-App Updates
- Built-in **GitHub Releases** update checker alerts you when a new version drops and lets you grab the latest APK directly.

---

## Download & Install

1. Open the [**Releases**](https://github.com/naishal988/music_player_assets/releases) page.
2. Download the latest universal APK (`app-foss-mobile-universal-debug.apk`).
3. Open the downloaded file on your Android device and tap **Install** *(enable "Install from unknown sources" if prompted by Android)*.

---

## What's New in `v2.0.4`
- Refined the landscape Full Player with clean left-side artwork, right-aligned controls, and cover-derived ambient gradients.
- Fixed intermittent black backdrop issues in lyrics mode and improved the split-view lyrics toggle with auto-hiding controls.
- Locked non-player tabs to portrait while preserving Full Player & Lyrics landscape mode (with a 5-second exit delay and immediate interaction guard).
- Redesigned home-screen widgets to match the dark liquid-glass aesthetic.

---

## Tech Stack
- **Language & UI:** Kotlin, Jetpack Compose
- **Media & Playback:** AndroidX Media3 (ExoPlayer)
- **Distribution & Updates:** GitHub Releases

---

## Connect

**Experience my interactive Web OS & Portfolio:**  
https://naishal988.naishalpnadiya988.workers.dev

**Explore my GitHub & Projects:**  
https://github.com/naishal988

`#Naishal988` `#NaishalNadiya`
