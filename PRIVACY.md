# Privacy Policy for fokused

**Effective Date:** December 23, 2026
**Owner & Developer:** Om

fokused is built to be offline-first and privacy-respecting. This Privacy Policy explains what data is processed and where it is stored when you use **fokused** for Windows and Android.

## 1. Local Data (Stays on Your Device)
By default, **fokused works fully offline without creating an account**. The following data stays strictly on your device (`%LOCALAPPDATA%\fokused-native` on Windows):
- Study sessions, subjects, daily goals, and statistics
- Tasks, priorities, deadlines, and calendar notes
- Hobbies, personal notes, and completion streaks
- Custom local wallpapers, subject photos, and hobby photos
- Appearance, sound, and timer preferences

We do **not** upload or read your local study logs, personal photos, or wallpapers.

## 2. Optional Social Features — Circles (Beta)
If you **explicitly choose to sign in** to **Circles** (using Email or Google Sign-In via Firebase Authentication), the following minimal data is stored securely in Google Firebase (Singapore, `asia-southeast1`) to power social accountability features:
- Account email & unique authentication ID (managed by Firebase Authentication)
- Chosen `@username` handle and optional profile picture
- Friend requests, mutual friend connections, blocks, and study group memberships
- Live focus status (when **"Share my live focus session"** is toggled **ON**): current subject/status, running state, and elapsed session timestamp
- 1 vs 1 focus challenge parameters (host, duration goal, start time, score, winner)

You can turn off live session sharing at any time inside **Circles → Study together**, remove or block friends, or sign out completely.

## 2.5. Optional Discord Rich Presence (Windows)
When Discord Desktop is running on your PC, **fokused** can share your active study status (app name, timer mode, running/paused state, live elapsed/remaining time, and optionally your active subject name) directly through Discord's local IPC pipe (`discord-ipc-*`). No data passes through any fokused server. You can turn off Discord Rich Presence or hide your subject name anytime in **Settings → Discord presence**.

## 3. Data Sharing & Advertising
- **No ads.**
- **No third-party tracking or analytics SDKs.**
- **No selling or renting of user data.**

## 4. Data Deletion
- **Local data:** Uninstall fokused and check *"Also delete local study data"* (or delete `%LOCALAPPDATA%\fokused-native` manually).
- **Circles account data:** Email **om.zesty1@gmail.com** to request deletion of your Circles account and associated records.

## 5. Contact & Feedback
For privacy, support, feedback, or bug reports regarding **fokused**, email **om.zesty1@gmail.com** (or use **Settings → Feedback** inside the Windows app).

© 2026 Om. All rights reserved.
