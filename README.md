# Chromecast Remote — No Ads

Android Studio project for a custom Chromecast with Google TV remote UI inspired by the supplied screenshot.

## Current build
This first project establishes the complete ad-free remote UI and app structure. The actual Google TV Remote v2 transport is intentionally isolated for the next integration step rather than pretending the placeholder buttons are already connected.

## Target
- Chromecast with Google TV / Android TV Remote Service v2
- Android 8+
- Local Wi-Fi only
- No advertising SDK
- No analytics SDK

## Protocol integration planned
The production connection layer should use Android TV Remote v2: mDNS discovery (`_androidtvremote2._tcp`), pairing on TCP 6467, and the persistent remote session on TCP 6466 using mutually authenticated TLS and protobuf messages. This is an unofficial interoperability protocol used by existing open-source clients.

## Build
Open the folder in Android Studio, let Gradle sync, then Build > Build APK(s).

## Build from an Android phone (GitHub Actions)
1. Sign in to GitHub in your phone browser and create a new **public or private repository**.
2. Upload the contents of this project ZIP (extract it first; upload the project files and folders, not the ZIP itself).
3. Open the repository's **Actions** tab and enable Actions if prompted.
4. Choose **Build Android APK** → **Run workflow**.
5. When the run finishes, open it and download the `ChromecastRemote-debug-apk` artifact. Extract the downloaded artifact ZIP to get `app-debug.apk`.
6. Open the APK on your phone and allow installation from that browser/files app if Android asks.

Note: this workflow builds the current UI prototype only. Pairing and remote-control buttons are not yet connected to Chromecast. Do not treat this APK as a working TV remote until the Remote v2 connection implementation is completed and tested.
