# Haven

A small home-screen launcher for Android 8+ with a PIN-gated vault for
work-profile apps. Built for a non-root Moto G 2025 on Android 15.

## Download

Latest APK: **[Haven-release.apk](https://github.com/maltsoup/haven/releases/latest/download/Haven-release.apk)**

- Version: 1.4 (versionCode 5)
- Package: `com.example.haven`
- SHA-256: `977013ce4f86e501c7b9e5a359b2c0490d1f79f7d83ef4ce2bf18b841b805fb5`
- Signed with the same key as 1.3, so it updates in place.

## Lock-screen test (new in 1.4)

1. Install or update the APK.
2. Set a vault PIN if you do not have one.
3. Open **⋮ → Set home PIN (dual-PIN test)** and choose a different
   4-digit PIN.
4. Open **⋮ → Turn on lock-screen test**. Android sends you to
   **Display over other apps**; allow Haven. Then allow notifications.
5. After each phone unlock, a full-screen Haven clock + PIN page appears.
   The **home PIN** dismisses it and returns to normal apps. The **vault PIN**
   opens the hidden/work apps directly.
6. Use **⋮ → Preview lock screen** to show it on demand, or **Turn off
   lock-screen test** to stop it. The ongoing notification also has a
   **Turn off** action.

The lock screen needs both PINs to be different. It is an app-level overlay
that appears **after** the real Android lock screen, not a replacement for
it. It can be skipped with the button on its page and does not secure the
phone. It uses a foreground service plus **Display over other apps**; some
OEM builds may delay or block the automatic page. If overlay permission is
removed, Haven falls back to its in-app startup gate.

## Dual-PIN test

When the lock-screen test is **off**, Haven's startup gate accepts either
PIN:

1. Open **⋮ → Lock Haven now**, turn the screen off, or relaunch Haven.
2. Enter the **home PIN** to open normal apps.
3. Enter the **vault PIN** to open the hidden/work apps.

The two PINs must be different. The home PIN is optional; remove it from the
same menu to turn the dual-PIN gate off. This is an app-level gate, not a
second OS password. Another launcher, Settings, notifications, or clearing
Haven's app data can bypass it. The OS work-profile PIN is the real boundary
for work apps.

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
- The lock-screen service, dual-PIN gate, and DPC/provisioning path are not
  runtime-tested here (no device or emulator in the workspace).
- If something fails on the phone, note the exact screen/step and capture
  `adb logcat`.
