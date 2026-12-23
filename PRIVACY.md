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

## 3. Data Sharing & Advertising
- **No ads.**
- **No third-party tracking or analytics SDKs.**
- **No selling or renting of user data.**

## 4. Data Deletion
- **Local data:** Uninstall fokused and check *"Also delete local study data"* (or delete `%LOCALAPPDATA%\fokused-native` manually).
- **Circles account data:** Contact the developer via the support contact listed on the Microsoft Store / GitHub Releases page to request deletion of your Circles account and associated records.

## 5. Contact
For privacy or support questions regarding **fokused**, please reach out via the developer contact listed on the official Microsoft Store listing or open an issue on the public `fokused-releases` GitHub page.

© 2026 Om. All rights reserved.
