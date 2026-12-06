# Haven

A small home-screen launcher for Android 8+ with a PIN-gated vault for
work-profile apps. Built for a non-root Moto G 2025 on Android 15.

## Download

Latest APK: **[Haven-release.apk](https://github.com/maltsoup/haven/releases/latest/download/Haven-release.apk)**

- Version: 1.3 (versionCode 4)
- Package: `com.example.haven`
- SHA-256: `23b0f7dbc0e92d1b9cfcd6c4ebf0706ec7128940524189f0b42e8e7a69e93494`
- Signed with the same key as 1.2, so it updates in place.

## Dual-PIN test

1. Install or update the APK.
2. Open Haven and set a vault PIN if you do not have one.
3. Open **⋮ → Set home PIN (dual-PIN test)** and choose a different
   4-digit PIN.
4. Open **⋮ → Lock Haven now**, turn the screen off, or relaunch Haven.
5. Enter the **home PIN** to open normal apps. Enter the **vault PIN** to open
   the hidden/work apps.

The two PINs must be different. The home PIN is optional; remove it from the
same menu to turn the dual-PIN gate off.

**This is not a system lock screen.** It is an app-level gate. Another
launcher, Settings, notifications, or clearing Haven's app data can bypass it.
The OS work-profile PIN is the real boundary for work apps.

## Work profile

Haven 1.2+ can create and own its own Android work profile as a DPC. Android
allows only one work profile, so moving from Shelter requires removing
Shelter's profile first — that deletes its apps and data. Haven cannot adopt
another app's profile. The Shelter-backed mode still works if you do not
migrate.

Work apps remain visible to Android in Settings, notifications, and recents.
Haven cannot hide them from the OS.

See `Haven-INSTALL.txt` for full setup and migration steps.

## Notes

- Compile, package, and lint checks pass.
- The dual-PIN gate and the DPC/provisioning path are not runtime-tested here
  (no device or emulator in the workspace).
- If something fails on the phone, note the exact screen/step and capture
  `adb logcat`.
