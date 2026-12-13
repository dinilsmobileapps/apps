# ATAX Remote — Mobile Downloads

Public binary-only downloads portal for **ATAX Remote Mobile** (Android and iOS).

> **Note:** This repository distributes compiled release binaries and update manifests only. The application source code is maintained in private repositories.

## Android (`.apk`)

1. Check [`android-latest.json`](./android-latest.json) or visit the [GitHub Releases](https://github.com/dinilsmobileapps/apps/releases) page to download the latest signed Android APK.
2. Verify the SHA-256 checksum against the `sha256` field in `android-latest.json`:
   ```bash
   # macOS
   shasum -a 256 atax-remote-android.apk

   # Linux
   sha256sum atax-remote-android.apk
   ```
3. Transfer or open the APK on your Android device to install (enable **Install unknown apps** if prompted).

## iOS (`.ipa` / TestFlight)

1. Check [`ios-latest.json`](./ios-latest.json) or visit the [GitHub Releases](https://github.com/dinilsmobileapps/apps/releases) page for the latest iOS build or TestFlight distribution notes.
2. Install via TestFlight when available, or verify the `.ipa` SHA-256 checksum against `ios-latest.json` before sideloading via Xcode / Apple Configurator:
   ```bash
   shasum -a 256 atax-remote-ios.ipa
   ```

## Release Manifests

- **Android**: [`android-latest.json`](./android-latest.json) (`versionCode`, `versionName`, `downloadUrl`, `releaseNotes`, `sha256`, `mandatory`, `publishedAt`)
- **iOS**: [`ios-latest.json`](./ios-latest.json) (`version`, `buildNumber`, `downloadUrl`, `releaseNotes`, `sha256`, `publishedAt`)
