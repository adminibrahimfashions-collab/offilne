# Offline Mode (Kotlin Multiplatform, desktop build)
Desktop run: `gradle :core:run`   Android: `gradle :androidApp:installDebug` (needs Android SDK 34)
Run   Test: `gradle :core:desktopTest`   (JDK 17+, Gradle 8+)
Two devices on the same Wi-Fi/hotspot: paste each other's pairing card, compare the safety number, chat.

Included: E2EE chats, receipts, offline queue + resend, mesh relay (hop limit, dedup, store-and-forward),
encrypted local state, QR-card pairing, replies, edit/delete (author only), reactions, star/pin/archive/mute,
search, disappearing messages, groups with admins (pairwise-encrypted fan-out), polls, events + RSVP,
24 h status, chunked files, voice notes.

Android app (minimal chat screen) with Bluetooth LE transport + LAN, mesh across both.

Not yet: Wi-Fi Direct / Apple Multipeer adapters, Android UI for files/voice/events/status, voice/video calls (WebRTC), iOS target,
Double Ratchet, QR image render/scan, forwarding UI, themes/wallpaper, chat lock, backup/restore, group call.

## Android APK
Option A (no setup): push this folder to a GitHub repo -> Actions -> "Build Android APK" -> download `offline-mode-debug-apk`.
Option B: open the folder in Android Studio, plug in a phone, press Run.
Android app: pairing, chats, groups, polls, events/RSVP, status, files, voice notes, search, star/pin/mute/archive,
Bluetooth LE + LAN mesh, foreground service (keeps relaying), private notifications.
