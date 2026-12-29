# Mahean City — Android WebView APK Project

This project loads **https://maheancity.com/** directly inside a native Android `WebView` (no API required).
Login cookies, sessions, pull-to-refresh, file uploads, downloads, and back-button navigation work natively.

## Option 1: Build APK for Free Without Android Studio (GitHub Actions)

1. Create a new repository on GitHub.
2. Upload all extracted files from this ZIP (make sure `.github/workflows/build-apk.yml` is included).
3. Go to the **Actions** tab on GitHub and wait ~2–3 minutes for **Build Android APK** to finish.
4. Click the completed run and download the **MaheanCity-APK** artifact containing `app-debug.apk`.
5. Transfer `app-debug.apk` to your Android phone and install it.

## Option 2: Build APK Using Android Studio

1. Open this folder in **Android Studio** (Giraffe / Hedgehog / Jellyfish or newer).
2. Let Gradle sync finish automatically.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Find your APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Configuration

- **Target URL**: `https://maheancity.com/`
- **Package ID**: `com.maheancity.app`
- **Version**: `1.0.0`
