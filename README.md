<div align="center">

<img src="screenshots/hero-banner.png" alt="fokused 1.0 Banner" width="100%" />

# ⚡ fokused

**Silence the noise. Own your focus.**

A calm, distraction-free study timer, task manager, stats dashboard, and silent accountability workspace — crafted natively for **Windows x64** and **Android** by **Om**.

[![Latest Release](https://img.shields.io/badge/release-v1.1%20%7C%201.2-white?style=for-the-badge)](../../releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-Download%20.exe-111116?style=for-the-badge&logo=windows)](../../releases/latest/download/fokused-Setup-1.1-x64.exe)
[![Android APK](https://img.shields.io/badge/Android-Download%20.apk-3ED68D?style=for-the-badge&logo=android)](../../releases/latest/download/fokused-android-1.2.apk)
[![Privacy Policy](https://img.shields.io/badge/Privacy-Offline--First-111116?style=for-the-badge)](PRIVACY.md)

</div>

---

## Downloads

Visit **[Releases → Latest](../../releases/latest)** to download the official compiled builds:

| Platform | File | Version | Notes |
|---|---|---|---|
| **Windows (x64)** | [**`fokused-Setup-1.1-x64.exe`**](../../releases/latest/download/fokused-Setup-1.1-x64.exe) | `1.1` | `122.9 MB` · Windows 10/11 · Native C# WPF · Auto-updater built-in |
| **Android** | [**`fokused-android-1.2.apk`**](../../releases/latest/download/fokused-android-1.2.apk) | `1.2` | `138.9 MB` · Android 8.0+ · Native Kotlin · Official signed release + auto-updater |

> **Windows SmartScreen note:** Because the direct GitHub download isn't paid code-signed, Windows may show *"Windows protected your PC"*. Click **More info → Run anyway** to install safely. You can verify the installer hash against [`SHA256SUMS.txt`](SHA256SUMS.txt) attached to every release.

> **Source code:** Official builds only — **fokused** is proprietary closed-source software.

---

## Windows Screenshots (v1.0)

| Home & Daily Goal | 8 Focus Workspaces |
|---|---|
| <img src="screenshots/windows-home.png" alt="fokused Home screen" width="100%" /> | <img src="screenshots/windows-focus-layouts.png" alt="8 Focus layouts" width="100%" /> |
| **20 Built-in Wallpapers (10 Live + 10 Static)** | **Stats, Heatmap Calendar & Tasks** |
| <img src="screenshots/windows-wallpapers.png" alt="20 Built-in Wallpapers" width="100%" /> | <img src="screenshots/windows-stats-calendar.png" alt="Stats, Heatmap Calendar & Tasks" width="100%" /> |
| **Circles `BETA` · Study Together** | **Circles `BETA` · 1 vs 1 Focus Duels** |
| <img src="screenshots/windows-circles-study-together.png" alt="Circles Study Together" width="100%" /> | <img src="screenshots/windows-circles-duel.png" alt="Circles 1v1 Duel" width="100%" /> |
| **Study Rooms & Friend Profiles** | **Shareable 9:16 Victory Cards** |
| <img src="screenshots/windows-circles-rooms-friends.png" alt="Study Rooms and Friend Profiles" width="100%" /> | <img src="screenshots/windows-victory-card.png" alt="Shareable 9:16 Victory Cards" width="100%" /> |

<p align="center">
  <strong>Discord Rich Presence &amp; Direct Feedback</strong><br />
  <img src="screenshots/windows-discord-feedback.png" alt="Discord Rich Presence and Feedback" width="96%" />
</p>

## Android Screenshots (v3.2.0)

<p align="center">
  <strong>Focus Workspaces, 10 Live MP4 Wallpapers &amp; Silent Circles BETA</strong><br />
  <img src="screenshots/android-focus-circles.png" alt="fokused Android Focus and Circles UI" width="100%" />
</p>

<p align="center">
  <strong>8 Focus Previews, Priority Tasks, Theme Heatmap Calendar &amp; Settings</strong><br />
  <img src="screenshots/android-gallery-calendar.png" alt="fokused Android Gallery, Tasks, Calendar and Settings" width="100%" />
</p>

---

## Features — Windows (`v1.0`, Native C# WPF)

### Focus & Timers
- **8 Selectable Focus Workspaces** — *Orbit Halo, Split Zen Studio, Flip Desk Clock, Horizon Minimal, Glass Sanctuary, Chronograph Dial, Ambient Split-Rail,* and *Solar Eclipse* — all previewable inside **Settings → Focus screen**.
- **Unified Single-Row Command Bar** — Switch seamlessly between `Stopwatch`, `Pomodoro`, `Countdown`, and your active subject in one clean bar.
- **Break & Overtime Handling** — Inline *Take a break / Start next session / Keep going* prompts plus a synthesized crystal bell completion ring that plays even when minimized.
- **True Fullscreen (`F11` / `Esc`)** — Covers the entire screen including the Windows taskbar for total focus.
- **Study Island & Mini Timer** — Two separate always-on-top floating windows hidden from Alt+Tab (`Ctrl+Shift+I` and `Ctrl+M`), with click-to-start/pause and remembered positions.
- **System Tray Operation** — Clicking `×` minimizes cleanly to the tray so active timers and alerts keep running (right-click the lightning bolt icon → **Quit** to exit).

### Themes, Live Wallpapers & Audio
- **Pure OLED & Adaptive Aero Glass** — Solid matte black cards in **OLED** mode, or smoked translucent glass that blends naturally with any wallpaper.
- **12 Color Themes & 13 Clock Styles** — Plus Manrope, Plus Jakarta Sans, and System fonts with customizable page transitions (`Silk`, `Aurora`, `Drift`, `Spring`, `Cascade`, `Iris`) scaled automatically to your monitor's highest refresh rate (`60 / 120 / 144 / 165 / 240 Hz`).
- **20 Built-in Wallpapers** — **10 seamless looping live videos** (up to `1440p` & native `60 fps` *Signal Pulse*) + **10 photographic static scenes**, live transparency slider, custom `.mp4`/image support, and **`Low / Balanced / Max`** quality settings.
- **36 Offline Soundscapes + Live Noise Mixer** — Pink, brown, white noise, and ocean waves that play instantly as you drag any slider.

### Productivity & Stats
- **Tasks & Study Plan** — Quick creation, Low/Medium/High priority, dark OLED deadline picker, inline editing, undo, and Pomodoro block suggestions.
- **Hobbies** — Local photos, personal notes, daily completion check-ins, and streak tracking.
- **Stats, Calendar & Share Cards** — Weekly graph, monthly insights, subject breakdown, rounded square **Calendar heatmap** with inline note previews, study history, and `1080×1240` PNG study cards.

### Circles `BETA` (Optional Silent Accountability)
- **Study Together** — Share your live focus session with quiet mood chips (`Deep work`, `Exam prep`, `Revision`, `Short break`), ticking live rings, and one-tap *Join their focus ↗*.
- **1 vs 1 Focus Duels** — Real-time lead indicator, local duel record & streak, instant rematch, and `1080×1920` PNG shareable victory cards.
- **Live Study Rooms (Groups)** — Create or join via 6-character invite codes, group daily goal bar, active member rings, and *Today's Focus Board*.
- **Friends & Profiles** — Add/accept/remove/block friends, invite codes, and minimal profile cards.

### Integrations & Feedback
- **Built-in Discord Rich Presence** — Automatically shows your studying status, mode, live elapsed/remaining timer, and active subject on Discord Desktop (zero servers, zero Firebase usage). Toggle on/off or hide your subject name anytime in **Settings → Discord presence**.
- **In-app Feedback** — Send bug reports or feature ideas directly to **om.zesty1@gmail.com** via **Settings → Feedback**.

---

## Features — Android (`1.2`, Native Kotlin)
- **Full Windows 1.0 Visual Parity** — Pure OLED & adaptive neutral smoked-glass surfaces, **12 theme palettes**, **Manrope** & **Plus Jakarta Sans**, **`Silk` & `Aurora`** transitions (plus Drift, Spring, Cascade, Iris), and **AMOLED at night**.
- **20 Full-Quality Built-in Wallpapers** — **10 uncompressed looping MP4 live videos** (up to `1440p` & native `60 fps` *Signal Pulse*) + **10 photographic static scenes**, live **transparency slider**, **`Low / Balanced / Max`** quality, and **custom local `.mp4` / photo picker**.
- **8 Selectable Focus Workspaces** — *Orbit Halo, Split Zen Studio, Flip Desk Clock, Horizon Minimal, Glass Sanctuary, Chronograph Dial, Ambient Split-Rail,* and *Solar Eclipse* — with a real **preview gallery in Settings**, **Concept 3 Unified Command Bar**, inline **Timer Settings** modal, and warm **Crystal Bell** completion chimes.
- **Lock In Mode & Widgets** — Distracting-app reminder (`LockInService`, cleanly accessible from Settings & Focus) plus **home screen timer widgets** and lock-screen controls.
- **36 Offline Soundscapes + Custom Mixes** — Smooth fade-in/out audio mixer with presets (*Rainy library, Forest dusk, Warm cabin*) and saveable custom mixes.
- **Tasks, Hobbies & Heatmap Calendar** — Priority quick-add, real Android **`DatePickerDialog`** deadlines, **Undo delete**, Hobbies with **streaks / Remove photo / Delete**, and **theme-aware square Calendar heatmap** with inline note snippets.
- **Silent Circles `BETA` & Nearby** — *Study Together* live rings, *1 vs 1* focus duels with **`1080×1920` PNG Victory Card** sharing, *Live Study Rooms*, *Friends* with Block option, calendar sharing, and Bluetooth Nearby chat.
- **In-app Feedback & Cross-Device Sync Ready** — Direct feedback to **om.zesty1@gmail.com**, crash diagnostics, and built-in Firebase Spark-efficient sync engine (`Android ↔ Windows`) ready alongside manual JSON transfer.

---

## Privacy & Verification
- **Offline-first & ad-free:** Read our full **[Privacy Policy](PRIVACY.md)**.
- **Verify Downloads (SHA-256):**
  ```powershell
  Get-FileHash .\fokused-Setup-1.1-x64.exe -Algorithm SHA256
  Get-FileHash .\fokused-android-1.2.apk -Algorithm SHA256
  ```
  Compare both outputs with [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Legal Notice
© 2026 **Om** (Creator & Sole Owner of **fokused**). All rights reserved.
This repository distributes **official compiled builds only**. Copying, rebranding, modifying, redistributing, or reverse engineering any part of **fokused** without express written permission from Om is strictly prohibited. Official builds are licensed solely for personal, non-commercial use.
