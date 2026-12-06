# Haven

A small home-screen launcher for Android 8+ with a PIN-gated vault for
work-profile apps. Built for a non-root Moto G 2025 on Android 15.

## Download

Latest APK: **[Haven-release.apk](https://github.com/maltsoup/haven/releases/latest/download/Haven-release.apk)**

- Version: 1.2 (versionCode 3)
- Package: `com.example.haven`
- SHA-256: `0990e6181f7f50d3dbe2bcd0f0d47cc88b1a144d79f23d63a62c1e01be7fff24`
- Signed with the same key as 1.1, so it updates in place.

## Install

1. Download the APK on the phone.
2. Open it and allow installs from the browser/files app if Android asks.
3. Open **Haven** and set it as the home app.
4. Long-press the time on the home screen to set the vault PIN.

See `Haven-INSTALL.txt` for the full setup and the Shelter migration steps.

## Notes

Haven 1.2 can create and own its own Android work profile. Android allows only
one work profile, so moving from Shelter requires removing Shelter's profile
first — that deletes its apps and data. Haven cannot adopt another app's
profile. The Shelter-backed mode still works if you do not migrate.

The vault PIN is an app-level gate. In Haven-owned mode, Android can enforce a
separate OS work PIN as the stronger boundary. Work apps remain visible to
Android in Settings, notifications, and recents.
