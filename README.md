# ATAX / ATAVERSE Remote — Mobile Downloads

Public binary-only downloads portal for **ATAX Remote Mobile** and **ATAVERSE Remote Mobile** (Android and iOS).

> This repository distributes compiled release binaries and update manifests only. Application source code is maintained in private platform repositories.

## ATAX Remote

Existing ATAX Remote releases and update feeds remain unchanged.

### Android
1. Check [android-latest.json](./android-latest.json) or visit [GitHub Releases](https://github.com/dinilsmobileapps/apps/releases) for the latest signed Android APK.
2. Verify the SHA-256 checksum against the `sha256` field in `android-latest.json`.

### iOS
1. Check [ios-latest.json](./ios-latest.json) or visit [GitHub Releases](https://github.com/dinilsmobileapps/apps/releases) for the latest iOS build or TestFlight notes.
2. Verify the IPA SHA-256 against `ios-latest.json` before sideloading through a supported Apple development route.

## ATAVERSE Remote

ATAVERSE binaries are published from the private `ataverse-remote-android` and `ataverse-remote-ios` repositories into this same public repository. ATAVERSE uses separate release tags and manifests so it cannot overwrite ATAX Remote's update feeds.

### Android
- Latest modern APK metadata: [ataverse-android-latest.json](./ataverse-android-latest.json)
- Latest legacy APK metadata: [ataverse-android-legacy-latest.json](./ataverse-android-legacy-latest.json)
- Release assets: [GitHub Releases](https://github.com/dinilsmobileapps/apps/releases)

### iOS
- Latest IPA metadata: [ataverse-ios-latest.json](./ataverse-ios-latest.json)
- Release assets: [GitHub Releases](https://github.com/dinilsmobileapps/apps/releases)

## Release manifest policy

- ATAX Android: `android-latest.json` and `android-legacy-latest.json`
- ATAX iOS: `ios-latest.json`
- ATAVERSE Android: `ataverse-android-latest.json` and `ataverse-android-legacy-latest.json`
- ATAVERSE iOS: `ataverse-ios-latest.json`

Each manifest records version information, release/download URLs, publication time, and SHA-256 checksums. The manifests are created or updated when the corresponding private source repository publishes a release.
