# Haven

A small home-screen launcher for Android 8+ with a PIN-gated vault for
work-profile apps and an optional KLCK-style custom lock screen. Built for a
non-root Moto G 2025 on Android 15.

## Download

Latest APK: **[Haven-release.apk](https://github.com/maltsoup/haven/releases/latest/download/Haven-release.apk)**

- Version: 1.6 (versionCode 7)
- Package: `com.example.haven`
- SHA-256: `f75b2b0e1e996448f5abdf7d2a7312797e8f670e1f062edc1db6bcdcb66b4efa`
- Signed with the same key as 1.5, so it updates in place.

## What's new in 1.6

1.5 could crash in a loop on some phones when the custom lock screen tried to
show over the keyguard. 1.6 stops that loop:

- The lock-screen activity, its service, and the foreground-service start are
  guarded. A failure no longer crashes the app repeatedly.
- After a lock-screen failure, the test turns itself off until you turn it on
  again.
- The crash is saved to `Downloads/Haven-crash.txt` (Android 10+) and posted as
  a **Haven crashed** notification. Tap it to Copy or Share the stack trace.
- The system bars are now hidden after the layout is attached, and a sticky
  service restart no longer immediately covers the phone.

If Haven still does not behave, open the **Haven crashed** notification (or
**Files → Downloads → Haven-crash.txt**) and share the first 20–30 lines,
especially the `Caused by` and `at com.example.haven...` lines.

## Custom lock screen (KLCK-style)

1. Install or update the APK.
2. Set a vault PIN and a different home PIN in Haven settings.
3. Open **⋮ → Turn on lock-screen test**. Allow **Display over other apps**
   when Android opens that setting, then allow notifications.
4. When the screen turns on, Haven shows a full-screen clock + PIN page over
   the phone's lock screen, with the system bars hidden.
5. Enter the **home PIN** to return to normal apps. Enter the **vault PIN** to
   open the hidden/work apps directly.
6. Use **⋮ → Preview lock screen** to show it on demand, or **⋮ → Turn off
   lock-screen test**. The ongoing notification also has a **Turn off** action.

**One Haven PIN vs two unlocks:** Android does not let a normal app replace or
unlock the system keyguard. If the phone has a secure screen lock, Android asks
for that device PIN/pattern/password/fingerprint after the Haven PIN. For a
single Haven-only PIN — the full KLCK effect — set the phone's screen lock to
**None/Swipe** for the test.

The page is an overlay. It can be skipped with its Skip button, Home, another
launcher, or Settings, and it does not secure the phone. It uses a foreground
service plus **Display over other apps**; some OEM builds may delay or block
the automatic page. If overlay permission is removed, Haven falls back to its
in-app startup gate.

## Dual-PIN test

When the custom lock screen is **off**, Haven's startup gate accepts either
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
- The custom lock screen, dual-PIN gate, and DPC/provisioning path are not
  runtime-tested here (no device or emulator in the workspace).
- If something fails on the phone, note the exact screen/step and capture
  `adb logcat`.
