<div align="center">

<img src="screenshots/hero-banner.png" alt="fokused 1.0 Banner" width="100%" />

# ⚡ fokused

**Silence the noise. Own your focus.**

A calm, distraction-free study timer, task manager, stats dashboard, and silent accountability workspace — crafted natively for **Windows x64** and **Android** by **Om**.

[![Latest Release](https://img.shields.io/badge/release-v1.0-white?style=for-the-badge)](../../releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-Download%20.exe-111116?style=for-the-badge&logo=windows)](../../releases/latest/download/fokused-Setup-1.0-x64.exe)
![Android](https://img.shields.io/badge/Android-3.2.0%20(Coming%20Soon)-111116?style=for-the-badge&logo=android)
[![Privacy Policy](https://img.shields.io/badge/Privacy-Offline--First-3ED68D?style=for-the-badge)](PRIVACY.md)

</div>

---

## Downloads

Visit **[Releases → Latest](../../releases/latest)** to download the official compiled builds:

| Platform | File | Version | Notes |
|---|---|---|---|
| **Windows (x64)** | [**`fokused-Setup-1.0-x64.exe`**](../../releases/latest/download/fokused-Setup-1.0-x64.exe) | `1.0` | Native C# WPF · Windows 10/11 · .NET Framework 4.8 (built-in) · Branded setup & uninstall wizard |
| **Android** | *Next APK drop coming soon* | `3.2.0` | Native Kotlin · Minimum Android 8.0+ |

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

*(Android screenshots will be added with the next APK release.)*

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

## Features — Android (`3.2.0`, Native Kotlin)
- Pure OLED minimalism with **Manrope** & **Plus Jakarta Sans** typography and **animated silver planet** on Home.
- **Stopwatch, Pomodoro & Countdown**, Break timer, **Clock gallery** (13 styles), **Theme gallery**, live & static wallpapers, and **36 offline ambient recordings**.
- **Tasks** with priorities & deadlines, **Hobbies** with local photos & streaks, **Weekly/Monthly Stats**, **Calendar heatmap** with daily notes, and shareable study cards.
- **Circles Social** — Email & Google Sign-In, `@username` handles, friend requests, direct & group chat with replies/reactions/read receipts, Study Together, and 1v1 focus challenges.
- **Offline-first privacy** — Local study data, hobbies, and photos stay on your phone; optional manual JSON transfer lets you move data between devices.

---

## Privacy & Verification
- **Offline-first & ad-free:** Read our full **[Privacy Policy](PRIVACY.md)**.
- **Verify Windows Installer SHA-256:**
  ```powershell
  Get-FileHash .\fokused-Setup-1.0-x64.exe -Algorithm SHA256
  ```
  Compare the output with [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Legal Notice
© 2026 **Om** (Creator & Sole Owner of **fokused**). All rights reserved.
This repository distributes **official compiled builds only**. Copying, rebranding, modifying, redistributing, or reverse engineering any part of **fokused** without express written permission from Om is strictly prohibited. Official builds are licensed solely for personal, non-commercial use.
