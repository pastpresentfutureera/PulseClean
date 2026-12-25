# PulseClean Boost — Android Cleaner, One-Tap Widget & CyberShield

## Key Features
- **One-Tap Home Screen Widget (4x2)**: Boost RAM & clear cache directly from your Android home screen using `PendingIntent.FLAG_IMMUTABLE`.
- **Offline-First Cybersecurity**: Zero `INTERNET` permission in `AndroidManifest.xml`. No ads, no analytics, no telemetry.
- **Hardware-Backed Encryption**: Safe-list and boost history stored via Android Keystore `AES256_GCM` (`EncryptedSharedPreferences`).
- **R8 Release Hardening**: Minified & obfuscated release builds with debug logs stripped.

## How to Build the Installable .APK

### Option 1: Using Android Studio (Windows / macOS / Linux)
1. Unzip this project folder.
2. Open **Android Studio** -> **Open** -> select the unzipped folder.
3. Wait for Gradle Sync to finish.
4. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** (or **Generate Signed Bundle / APK** for release).
5. Transfer `app-debug.apk` or `app-release.apk` to your Android phone and tap to install.

### Option 2: Free Cloud APK Build via GitHub Actions (No Android Studio Required)
1. Push this folder to a private GitHub repository.
2. Open the **Actions** tab -> run **Build PulseClean Android APK**.
3. Download the **PulseClean-Boost-APK** artifact directly to your phone!

## Important Android 11–15 Behavior Note
Modern Android enforces app sandbox isolation: third-party apps cannot silently delete another app's private `cacheDir` without root. PulseClean accurately measures per-app cache via `StorageStatsManager`, clears internal/shared temporary caches, stops background processes via `ActivityManager.killBackgroundProcesses()`, and links directly to Android's native Storage Cleaner for deep third-party cache sweeps.
