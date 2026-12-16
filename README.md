# Nihongo Quest

An interactive, gamified Japanese learning app with kana charts, a writing pad, spaced-repetition drills, daily quests, XP, levels, streaks, and trophies.

The project ships as both an installable PWA and a native Android WebView app, with the compiled APK included in the repository.

## Download the Android APK

The latest ready-to-install build is **[`NihongoQuest.apk`](NihongoQuest.apk)** in the root of this repository.

- **Package:** `com.nihongoquest.app`
- **Version:** 1.0.0
- **Requirements:** Android 7.0 (API 24) or newer
- **Signing:** Debug-signed (installable via sideloading; not configured for Play Store publishing)

Copy the APK to an Android device, open it, and allow installation from unknown sources if prompted.

## Project structure

```
.
├── NihongoQuest.apk        # Prebuilt, signed Android debug APK
├── www/                    # Mobile web app / PWA
│   ├── index.html
│   ├── manifest.json
│   ├── sw.js
│   └── icon-*.png
├── android/                # Native Android Studio project (WebView wrapper)
│   └── app/src/main/
│       ├── assets/www/     # Web app bundled into the APK
│       ├── java/com/nihongoquest/app/MainActivity.java
│       └── res/values/styles.xml
└── .github/workflows/      # GitHub Actions workflow that builds the APK
```

## Run as a PWA

1. Host the `www/` folder on any static host (GitHub Pages, Netlify, Cloudflare Pages, Vercel).
2. Open the URL in Chrome on Android or Safari on iOS.
3. Choose **Install App** or **Add to Home Screen**.

## Build the APK locally

Requirements: JDK 17, Android SDK Platform 34, Build-Tools 34.0.0, and Gradle 8.7+.

```bash
cd android
gradle assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

## Build the APK in the cloud

Push to the `main` branch or run the **Build Android APK** workflow manually from the **Actions** tab. Download the `nihongo-quest-debug-apk` artifact when the run completes.
