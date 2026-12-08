# Android, Flutter, and eink development

Standing guide for this operator.
It covers three related jobs that share a toolchain but not a UI target.

A Boox-class Android eink tablet is the product we are gaining confidence for.
There is no eink tablet on the desk yet.
The Android emulator is for compile, layout, keyboard, and sideload practice.
It does **not** simulate paper, ghosting, or refresh modes.

A Chromebook is another Android container, not a design target.
Do not install host packages or edit Bimker unless the operator asked.

Working demo: [`/home/salotz/local/work/eink-hello`](/home/salotz/local/work/eink-hello).
Do not grow that demo into the text editor.
Copy its `mise.toml`, `pitchfork.toml`, and `.tasks/` into a **new** project.

## Explanation

### Dart and Flutter

Flutter is a UI toolkit.
Dart is the language.
This host’s first use is **Android only**.
Do not add iOS, web, or Linux targets unless asked.

Pin Flutter in the **project** `mise.toml`, not in global mise.
Java 21 (Temurin) is already in global mise and is enough for current Android Gradle.

Upstream: [Flutter documentation](https://docs.flutter.dev/).

### Standard Android

An Android app ships as an APK (`adb install`, sideload) or an AAB (Play).
The CLI toolchain is the SDK, `adb`, the emulator, and a JDK.
Android Studio is **not** installed on this host.

Play Store is deferred.

Upstream: [Android command-line tools](https://developer.android.com/studio/command-line).

### Eink Android (Boox-class)

Onyx Boox and similar tablets run Android.
Sideload is the same `adb` path as any other device.
The panel is slow, grayscale, and ghosts.

Until a real device exists, put eink constraints in the **app**
(contrast, no animation, paging).
Do not add the Onyx SDK until an APK already runs on a real Boox.
Firmware per-app refresh is enough for a first editor.

Onyx UI notes: [Eink-Develop-Guide](https://github.com/onyx-intl/OnyxAndroidDemo/blob/master/doc/Eink-Develop-Guide.md).
SDK samples: [onyx-intl/OnyxAndroidDemo](https://github.com/onyx-intl/OnyxAndroidDemo).

### What lives where

One **Android SDK** on the host (Bimker `android-sdk`).
Flutter, pitchfork, and the AVD **name** are per project.
All AVDs share [`~/.local/share/android/avd`](/home/salotz/.local/share/android/avd)
(`XDG_DATA_HOME`).
Phone vs eink is a different AVD name, not a second SDK tree.

The emulator GUI is long-lived.
[Pitchfork](https://pitchfork.jdx.dev/) supervises it.
`flutter run` stays in the foreground for hot reload.

## How to: install the host SDK (once)

Java is already configured (`temurin-21` in
[`lib/configs/mise/global_config.toml`](/home/salotz/.bimker/lib/configs/mise/global_config.toml)).

```sh
~/.bimker/lib/installers/android-sdk.sh
~/.bimker/lib/setups/android-sdk.sh
```

Several GB.
Accepts Google Android SDK licenses.
Does **not** create an AVD.
Operator docs: [android-sdk.md](/home/salotz/.bimker/docs/android-sdk.md).

Do not add Flutter to global mise unless many Flutter repos need it on PATH everywhere.
Do not add a bimhaw `android.sh` unless `adb` should be on PATH in every shell.
Do not copy `~/.local/opt/android-sdk` into a project.

## How to: inner loop (eink-hello)

Do this on the **graphical host session** (Konsole), not in a sandbox.

```sh
cd /home/salotz/local/work/eink-hello
mise trust
mise install
mise run emulator
mise run run
```

`mise run emulator` starts the AVD via pitchfork and **returns the prompt**.
`mise run run` waits for `adb`, then `flutter run -d emulator-5554`.
Hot reload with `r` in that terminal.

| Task | Role |
| --- | --- |
| `mise run preload` | Ensure system image + AVD `eink_tablet` |
| `mise run emulator` | Start GUI, return immediately |
| `mise run emulator:stop` | Stop GUI and leftover qemu |
| `mise run emulator:logs` | Pitchfork logs |
| `mise run run` | `adb wait-for-device` + `flutter run` |

Do not use `flutter emulators --launch`.
Do not pass `-d android`.
Flutter matches **name or id**; the emulator id is `emulator-5554`.
Linux and Chrome show up as devices but this project is Android-only.

`C-c` in the `flutter run` terminal stops hot reload only.
The emulator stays up until `mise run emulator:stop`.

The hello-world screen has **no text field**.
Keys will not appear to do anything until the app has an input widget.
Click the emulator window to give it focus.

This loop answers whether Dart compiles, whether the UI lays out, and whether an APK installs.
It does not answer whether the UI is acceptable on paper.

## How to: Wayland and emulator crashes

This host is Wayland.
The Android emulator Qt UI **crashes on native Wayland**.
The launcher defaults to XWayland: `QT_QPA_PLATFORM=xcb`.

To try native Wayland anyway (expect crashes):

```sh
QT_QPA_PLATFORM=wayland mise run emulator
```

`Authorization required, but no authorization protocol specified` means
`DISPLAY` is set and `XAUTHORITY` is not.
Start from a graphical terminal, or export both from the desktop session.

A crash often leaves AVD lock files.
No `qemu-system` process, but restart still dies:

```sh
mise run emulator:stop
rm -f ~/.local/share/android/avd/eink_tablet.avd/*.lock
mise run emulator
```

Eat/Emacs: pitchfork’s ready-spinner hides the cursor.
The emulator task starts with `-q` and `--delay 0` so that does not happen.
If the cursor is gone, `C-c` then `tput cnorm`.

Pitchfork “already running” is not an error.
Leave the window up and run `mise run run`.

## How to: later, a real device

### Boox (or other Android eink)

Enable Developer options, then USB or wireless debugging.

```sh
flutter devices
flutter run -d <device-id>
```

That is the eink inner loop once hardware exists.

### Chromebook

Settings → Linux → Develop Android apps → Enable ADB debugging.
Then `adb connect` / `adb install` from this machine, or `adb connect arc` in Crostini.
Managed / enrolled Chromebooks cannot enable ADB.
Do not use ChromeOS developer mode (powerwash) for emulator work.

### Play Store

Deferred.
Use an AAB and Play Console only if we decide we want store distribution.

## How to: eink-sane UI without the Onyx SDK

Follow Onyx’s short list:

- Black and white as the page colors (16-level gray).
- No transparent overlays on text or images.
- Prefer paging to animated scroll or drag.
- Avoid animation (ripples, splashes, implicit motion).
- Type at least 14 sp; prefer heavier weights if embedding fonts.
- Hit targets at least 36 dp in the center, 48 dp near edges.

In Flutter that usually means a high-contrast black/white theme, `NoSplash`,
zero-duration page transitions, and not using fling `ListView` as the primary
reading pattern when paging will do.

Add `onyxsdk-base` later only if OS refresh controls are not enough
(programmatic full refresh, pen, frontlight).
That is a MethodChannel, not a Bimker component.

## Reference

### Host paths

- Shared SDK: [`~/.local/opt/android-sdk`](/home/salotz/.local/opt/android-sdk)
- Shared AVD home: [`~/.local/share/android/avd`](/home/salotz/.local/share/android/avd)
- SDK download cache: [`~/.cache/android-sdk`](/home/salotz/.cache/android-sdk)
- Shared packages: [`lib/configs/android-sdk/packages.txt`](/home/salotz/.bimker/lib/configs/android-sdk/packages.txt)
- Demo: [`/home/salotz/local/work/eink-hello`](/home/salotz/local/work/eink-hello)
- Demo AVD: `eink_tablet` (1404×1872, 240 dpi, x86_64, API 35, `hw.keyboard=yes`)

### Project files (copy from eink-hello)

- [`mise.toml`](/home/salotz/local/work/eink-hello/mise.toml) — Flutter, Java, pitchfork, `ANDROID_*`, tasks
- [`pitchfork.toml`](/home/salotz/local/work/eink-hello/pitchfork.toml) — `[daemons.emulator]`, `ready_delay = 0`
- [`.tasks/preload.sh`](/home/salotz/local/work/eink-hello/.tasks/preload.sh) — system image + AVD
- [`.tasks/emulator.sh`](/home/salotz/local/work/eink-hello/.tasks/emulator.sh) — XWayland, stale locks, `-no-snapshot-load`
- [`.tasks/emulator-stop.sh`](/home/salotz/local/work/eink-hello/.tasks/emulator-stop.sh)

### Create an Android-only Flutter app

```sh
flutter create . --project-name eink_hello --org info.salotz --platforms android
```

Existing `lib/main.dart` and `pubspec.yaml` are kept unless `--overwrite`.

## What not to do

- Install Android Studio unless asked.
- Put Flutter in global mise for a first experiment.
- Put the Onyx SDK in Bimker.
- Copy the Android SDK into each project.
- Put eink-specific AVDs in Bimker.
- Treat the AVD as eink sign-off.
- Default the emulator to `QT_QPA_PLATFORM=wayland`.
- Use `flutter run -d android` (it will not match `emulator-5554`).
- Grow eink-hello into the text editor.
- Optimize for ChromeOS windowing or phone Material before a Boox exists.
- Enable ChromeOS developer mode for emulator work.
