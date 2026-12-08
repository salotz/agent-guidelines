---
name: android-flutter-eink
description: "Develop Dart/Flutter apps, standard Android apps, and Android apps for eink tablets (Boox-class). Use when working on Flutter, the Android SDK or emulator, APK sideloading, or eink UI constraints."
---

# Android, Flutter, and eink

Read the standing guide before installing tools or writing UI:

[android-flutter-eink.md](../../android-flutter-eink.md)

## Host rules for this skill

- One shared Bimker `android-sdk` at `~/.local/opt/android-sdk`.
- Flutter and pitchfork are project-local (`mise.toml`).
- Shared `ANDROID_AVD_HOME` under `XDG_DATA_HOME` (`~/.local/share/android/avd`).
- Different targets = different AVD **names**, not a second SDK.
- Inner loop: `mise run emulator` (returns immediately) then `mise run run`.
- Emulator GUI is a pitchfork daemon.
  Default `QT_QPA_PLATFORM=xcb` (XWayland). Native Wayland crashes this emulator.
- `flutter run -d emulator-5554`, never `-d android`.
- `C-c` stops hot reload only, not the emulator (`mise run emulator:stop`).
- Do not copy the SDK into a repo.
- Do not install Android Studio unless asked.
- Do not edit Bimker without confirmation.
- Do not treat the emulator as eink sign-off.
- Do not add the Onyx SDK until an APK already runs on a real Boox.
- Do not grow [`eink-hello`](/home/salotz/local/work/eink-hello) into the editor.
  Copy its mise/pitchfork/`.tasks/` into a new project.
