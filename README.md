<div align="center">

<img src="screenshots/hero-banner.png" alt="fokused Banner" width="100%" />

# ⚡ fokused

**Silence the noise. Own your focus.**

A calm, distraction-free study timer, task manager, stats dashboard, and silent accountability workspace — crafted natively for **Windows x64** and **Android** by **Om**.

[![Latest Release](https://img.shields.io/badge/release-Win%201.3.3%20%7C%20Android%201.3-white?style=for-the-badge)](../../releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-Download%201.3.3%20.exe-111116?style=for-the-badge&logo=windows)](../../releases/latest/download/fokused-Setup-1.3.3-x64.exe)
[![Android APK](https://img.shields.io/badge/Android-Download%201.3%20.apk-3ED68D?style=for-the-badge&logo=android)](../../releases/latest/download/fokused-android-1.3.apk)
[![Privacy Policy](https://img.shields.io/badge/Privacy-Offline--First-111116?style=for-the-badge)](PRIVACY.md)

</div>

---

## Downloads

Visit **[Releases → Latest](../../releases/latest)** to download the official compiled builds:

| Platform | File | Version | Notes |
|---|---|---|---|
| **Windows (x64)** | [**`fokused-Setup-1.3.3-x64.exe`**](../../releases/latest/download/fokused-Setup-1.3.3-x64.exe) | `1.3.3` | `122.9 MB` · Windows 10/11 · Native C# WPF · Restored smooth GPU video · Single scrim & clean entrances |
| **Android** | [**`fokused-android-1.3.apk`**](../../releases/latest/download/fokused-android-1.3.apk) | `1.3` | `138.9 MB` · Android 8.0+ · Native Kotlin · New Aero Glass Circles · Signal Pulse default · 1v1 fix |

> **Windows SmartScreen note:** Because the direct GitHub download isn't paid code-signed, Windows may show *"Windows protected your PC"*. Click **More info → Run anyway** to install safely. Verify both downloads against [`SHA256SUMS.txt`](SHA256SUMS.txt) attached to the release.

> **Auto-updates:** Both apps include **Settings → Updates** to check GitHub Releases directly with SHA-256 verification.

---

## Windows Screenshots (`v1.3.3`)

| 1. Home & Daily Goal | 2. 8 Focus Workspaces |
|---|---|
| <img src="screenshots/windows-home.png" alt="Windows Home screen" width="100%" /> | <img src="screenshots/windows-focus-layouts.png" alt="Windows 8 Focus workspaces" width="100%" /> |
| **3. 20 Built-in Wallpapers (10 Live + 10 Static)** | **4. Stats, Heatmap Calendar & Tasks** |
| <img src="screenshots/windows-wallpapers.png" alt="Windows 20 Built-in Wallpapers" width="100%" /> | <img src="screenshots/windows-stats-calendar.png" alt="Windows Stats, Heatmap Calendar & Tasks" width="100%" /> |

<p align="center">
  <strong>5. Circles <code>BETA</code> · Live 1 vs 1 Focus Duels &amp; Battle Bars</strong><br />
  <img src="screenshots/windows-circles-duel.png" alt="Windows Circles 1v1 Focus Duels" width="96%" />
</p>

---

## Android Screenshots (`v1.3`)

| 1. Focus & Signal Pulse (Default 60fps) | 2. Aero Glass Studio Circles `BETA` |
|---|---|
| <img src="screenshots/android-1-focus-signal-pulse.jpg" alt="Android Focus and Signal Pulse live wallpaper" width="100%" /> | <img src="screenshots/android-2-circles-aero-glass.jpg" alt="Android Aero Glass Studio Circles" width="100%" /> |
| **3. 20 Wallpapers & 12 Themes** | **4. Focus Gallery, Tasks & Soundscapes** |
| <img src="screenshots/android-3-wallpapers-themes.jpg" alt="Android 20 Wallpapers and 12 Themes" width="100%" /> | <img src="screenshots/android-4-tasks-sounds.jpg" alt="Android Focus Gallery, Tasks and Soundscapes" width="100%" /> |

<p align="center">
  <strong>5. Theme Heatmap Calendar, Hobbies &amp; In-App Updates</strong><br />
  <img src="screenshots/android-5-calendar-updates.jpg" alt="Android Calendar, Hobbies and Settings Updates" width="96%" />
</p>

---

## What's New in Windows `1.3.3` & Android `1.3`
- **Smooth GPU Live Wallpapers & Single Scrim Layer (Windows `1.3.3`):** Restored hardware GPU rendering (eliminating `1.3.2` lag), removed redundant 60 Hz manual video invalidation and stacked full-screen alpha overlays, cleared the poster frame once video opens, and switched live-video page entrances to transform-only (zero offscreen `Opacity` boxes).
- **Fullscreen `Alt+Tab` Fix (Windows `1.3.1`+):** Removed `Topmost = true` in fullscreen so `Alt+Tab` switches cleanly away from fokused.
- **Study Island Upgrade (Windows `1.3`):** Stays floating on top even when minimizing the main window (`-` button), hidden from Alt+Tab via `WS_EX_TOOLWINDOW`, and clicking the subject pill smoothly expands an OLED drawer to switch between up to 3 subjects right inside Study Island.
- **Discord Rich Presence Rebuilt (Windows `1.3`):** Persistent desired state, automatic **15-second IPC scan & reconnect**, live status countdown, and a manual **`Scan now`** button in **Settings → Discord presence**.
- **Signal Pulse Default Wallpaper (Both Platforms):** Fresh first-time installs on both Windows `1.3` and Android `1.3` now launch with the 60 fps **Signal Pulse** live video loop at balanced readability scrim.
- **Live 1 vs 1 Battle Bars Fixed (Both Platforms):**
  - Windows now pushes active focus progress every 5s (strictly clamped to Firebase rules), polls live while viewing `1 vs 1`, redraws on every score update, and renders live `MM:SS` progress.
  - Android fixes elapsed score calculation, `Number` deserialization (`Int`/`Long`/`Double`), and progress bar bounds.
- **New Android Circles `BETA` — Aero Glass Studio Mobile:** Direct twin of Windows Circles with unified underline sub-tabs (`Study together | 1 vs 1 | Friends | Groups`), glowing circular progress rings, live ticking timers, generous spacing, and automatic adaptation to **OLED**, **live/static wallpapers**, and all **12 themes**.
- **Signal Pulse Default Wallpaper (Android):** Fresh first-time installs launch with the smooth 60 fps **Signal Pulse** live video loop at balanced readability scrim.
- **Stability Fixes (Android):** Fixed the `1 vs 1` duplicate-input crash, `Groups` duplicate-label crash, and replaced per-redraw photo listeners with a cached `CirclePhotoCache`.

---

## Features — Windows (`v1.3.3`, Native C# WPF)

### Focus & Timers
- **8 Selectable Focus Workspaces** — *Orbit Halo, Split Zen Studio, Flip Desk Clock, Horizon Minimal, Glass Sanctuary, Chronograph Dial, Ambient Split-Rail,* and *Solar Eclipse* — previewable inside **Settings → Focus screen**.
- **Unified Single-Row Command Bar** — Switch seamlessly between `Stopwatch`, `Pomodoro`, `Countdown`, and your active subject in one bar.
- **Break & Overtime Handling** — Inline *Take a break / Start next session / Keep going* prompts plus synthesized crystal bell completion chimes that ring even when minimized.
- **True Fullscreen (`F11` / `Esc`)** — Covers the entire screen including the Windows taskbar.
- **Study Island & Mini Timer** — Two separate always-on-top floating windows hidden from Alt+Tab (`Ctrl+Shift+I` & `Ctrl+M`), with click-to-toggle playback and remembered positions.
- **System Tray Operation** — Pressing `×` minimizes cleanly to the tray so timers and alerts keep running (right-click the lightning bolt icon → **Quit** to exit).

### Personalization & Audio
- **Pure OLED & Adaptive Aero Glass** — Matte pure-black cards in **OLED** mode, or smoked translucent glass that blends smoothly over any wallpaper.
- **12 Themes, 13 Clock Styles & Smooth Transitions** — Manrope, Plus Jakarta Sans & System fonts, transitions (`Silk`, `Aurora`, `Drift`, `Spring`, `Cascade`, `Iris`), scaled to your monitor's max refresh rate (`60 / 120 / 144 / 165 / 240 Hz`).
- **20 Built-in Wallpapers** — **10 seamless live videos** (up to `1440p` & native `60 fps` *Signal Pulse*) + **10 photographic static scenes**, transparency slider, custom `.mp4`/image support, and **`Low / Balanced / Max`** quality.
- **36 Offline Soundscapes + Live Noise Mixer** — Instant playback as you drag any slider.

### Productivity, Circles `BETA` & Integrations
- **Tasks, Hobbies & Stats** — Priority tasks with dark date picker, hobbies with local photos & streaks, weekly graph, monthly insights, rounded square **Calendar heatmap** with inline notes, study history, and `1080×1240` PNG study cards.
- **Silent Circles `BETA`** — *Study Together* live rings & moods, live *1 vs 1* focus duels with `1080×1920` PNG victory cards, *Live Study Rooms* with 6-character invite codes, and *Friends* profile cards.
- **Built-in Discord Rich Presence** — Live studying status, mode, timer, and subject directly on Discord Desktop (zero servers, zero Firebase usage).
- **In-app Feedback & Auto-Updater** — Send notes directly to **om.zesty1@gmail.com** and update straight from GitHub Releases.

---

## Features — Android (`v1.3`, Native Kotlin)
- **Full Windows Visual Parity** — **12 theme palettes**, **Pure OLED & smoked Aero Glass**, **Manrope** & **Plus Jakarta Sans**, **`Silk` & `Aurora`** transitions, and **AMOLED at night**.
- **Signal Pulse Default + 20 Full-Quality Wallpapers** — **10 uncompressed looping MP4 live videos** (up to `1440p` / `60 fps`) + **10 photographic static scenes**, live **transparency slider**, **`Low / Balanced / Max`** quality, and **custom local `.mp4` / photo picker** (up to 80 MB).
- **8 Selectable Focus Workspaces** — Real **preview gallery in Settings**, **Concept 3 Unified Command Bar**, inline **Timer Settings** modal, and warm **Crystal Bell** completion chimes.
- **Lock In Mode & Home Widgets** — Distracting-app reminder (`LockInService`) plus home screen timer widgets and lock-screen controls.
- **36 Offline Soundscapes + Custom Mixes** — Smooth fade-in/out audio mixer with presets (*Rainy library, Forest dusk, Warm cabin*) and saveable custom mixes.
- **Tasks, Hobbies & Theme Heatmap Calendar** — Priority quick-add, real Android **`DatePickerDialog`** deadlines, **Undo delete**, Hobbies with streaks & photo controls, and square **Calendar heatmap** with inline note snippets.
- **New Aero Glass Studio Circles `BETA` & Nearby** — Unified underline tabs (`Study together | 1 vs 1 | Friends | Groups`), theme-adaptive glowing ring cards, live *1 vs 1* duels with **`1080×1920` PNG Victory Cards**, *Live Study Rooms* with copyable invite codes, *Friends* with Block & search, calendar sharing, and Bluetooth Nearby chat.
- **Auto-Updater, Feedback & Sync Ready** — GitHub Releases updater with **SHA-256** verification, direct feedback to **om.zesty1@gmail.com**, crash diagnostics, and Spark-efficient Firebase cross-device sync engine ready alongside manual JSON backup.

---

## Privacy & Verification
- **Offline-first & ad-free:** Read our full **[Privacy Policy](PRIVACY.md)**.
- **Verify Downloads (SHA-256):**
  ```powershell
  Get-FileHash .\fokused-Setup-1.3.3-x64.exe -Algorithm SHA256
  Get-FileHash .\fokused-android-1.3.apk -Algorithm SHA256
  ```
  Compare both outputs with [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Legal Notice
© 2026 **Om** (Creator & Sole Owner of **fokused**). All rights reserved.
This repository distributes **official compiled builds only**. Copying, rebranding, modifying, redistributing, or reverse engineering any part of **fokused** without express written permission from Om is strictly prohibited. Official builds are licensed solely for personal, non-commercial use.
