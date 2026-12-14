# Linux desktop GUI apps

How to *build* and *deliver* graphical apps on a Linux desktop.
Not a toolkit tutorial.

Load this when the artifact is a window, not a CLI.
For shippable CLIs see [CLI and application patterns](./cli-applications.md).
For process (git, comments, tests) see [Guidelines](./guidelines.md).

Host-specific lanes (which store is already in use, XDG paths, window manager) live in personal guidelines when that context is loaded.

## Lanes

Keep these separate.
Do not collapse them into one installer.

- Distro packages: DE-native apps the operator already trusts (Inkscape, Krita, and similar).
- Flatpak: third-party GUIs, and later your own app if you want a runtime, sandbox, and menu as part of install.
- AppImage or a user prefix (`~/.local/opt/<app>/`): apps *you* ship as files, especially personal tools and GitHub-release payloads.
- mise / packslip: CLI tools on `PATH`.
  Not a GUI installer.

A GUI is not installed when a command is on `PATH`.
It also needs a [desktop entry](https://specifications.freedesktop.org/desktop-entry-spec/latest/),
icons (usually hicolor),
and a toolkit runtime.

## AppImage is not a static binary

The pitch is one file and no store.
The implementation is a type-2 **runtime** (small ELF) glued to a **squashfs** of an [AppDir](https://docs.appimage.org/reference/appdir.html).

Linking is almost always **dynamic**:

- Bundled: the app and libraries that vary too much across distros (often the toolkit).
- From the host on purpose: glibc, GPU/DRI, often GLib and related SONAMEs.
  AppImage packaging uses an excludelist: do not ship those; use the system.

A fully static AppImage is possible and rare.
Treat runtime ABI drift as expected (example: a Qt wheel still `DT_NEEDED` `libgthread-2.0.so.0` after a host GLib drop that SONAME).

### AppDir

An AppDir is the *source* of an AppImage, not a generic Linux standard.
Origin: ROX Filer app directories.
The AppImage project specifies a variant.
`appimagetool` packs an AppDir; `--appimage-extract` reconstitutes it.

**Must** at the AppDir root (or tools refuse to pack):

- `AppRun`: entry point.
- `.DirIcon`: PNG for file managers.
- Exactly one `*.desktop`.
- An icon file whose basename matches `Icon=` (no extension in the desktop file).

**Convention:** a `usr/` tree (`bin`, `lib`, `share/applications`, `share/icons/hicolor/...`).
linuxdeploy builds that by default.

The bundled `Exec=` is AppDir-relative (`myapp` or `AppRun`).
That is correct *inside* the image.
A menu entry must run the **AppImage file**, so desktop install rewrites `Exec=`.

### Extract vs run vs mount

| Command | What it does |
| --- | --- |
| Run the AppImage | FUSE-mount under `/tmp/.mount_…`, run `AppRun`, unmount on exit. No files in cwd. |
| `--appimage-mount` | Same mount, print the path, wait until Ctrl-C. |
| `--appimage-extract` | Copy the **entire** AppDir to `./squashfs-root`. |
| `--appimage-extract '<pattern>'` | Copy **matching paths only**. |

Extraction is unsquash, not an installer.
It is not slow unless you unpack everything.
For a launcher you only need the root `.desktop` and icon (kilobytes).
`--appimage-extract` writes `squashfs-root` in **cwd**, not next to the AppImage.

AppImageLauncher / libappimage read those files from the squashfs by offset and never unpack the app.
Do not introduce AppImageLauncher unless the operator asked; it intercepts *all* AppImages.

### Desktop install (third-party shaped)

Treat the AppImage as the only payload (as if it came from a GitHub release):

1. Keep the file at a **stable path** (no version in the path the `.desktop` uses). Overwrite or retarget a symlink on update.
2. Pattern-extract `*.desktop` and the `Icon=` PNG.
3. Rewrite `Exec=` (and `TryExec=`) to the absolute AppImage path.
4. Copy the desktop file to `$XDG_DATA_HOME/applications/` (default `~/.local/share/applications/`).
5. Copy the icon to `$XDG_DATA_HOME/icons/hicolor/<size>/apps/`.
6. `desktop-file-validate`.
7. `update-desktop-database` on that applications dir if the menu is stale.
8. Delete the temp `squashfs-root`.

Do not install from the *project* `packaging/` tree when the goal is to test or document third-party delivery.
Menu launch is a graphical session: `WAYLAND_DISPLAY` is already set.
Terminals that are not in that session (detached multiplexers, some Emacs eat/shpool shells) often have `DISPLAY=:0` and no Xauthority; they are the wrong place to smoke-test a GUI.

Prefer native Wayland when the socket exists (`QT_QPA_PLATFORM=wayland` for Qt).
Do not assume xcb.

## Flatpak

Better lifecycle and shared dependencies: runtimes (`org.freedesktop.Platform`, `org.kde.Platform`, …), OSTree updates, sandbox and portals, `.desktop`/icons as part of install.

You do **not** need Flathub for *your* app.

Delivery options:

- Same machine: `flatpak-builder --user --install …`.
- One file: `flatpak build-bundle` → `.flatpak`, then `flatpak install --user ./app.flatpak`.
  The bundle is the app layer, not the runtime.
  Recipients still need the Platform (often from Flathub as a *runtime farm*).
  Bundles do not `flatpak update`.
- Private repo: `flatpak-builder --repo=…`, host on Pages/NAS/`file://`, ship a `.flatpakrepo` / `.flatpakref`.
  This is the real update story.
- Flathub: optional store listing.
  [Submission](https://docs.flathub.org/docs/for-app-authors/submission) is a GitHub PR (`new-pr` branch), manifest, MetaInfo, linter, volunteer review.
  Not "upload a file."
  Fine later; heavy for a personal tool.

Official offline path with runtimes included is [`create-usb`](https://docs.flatpak.org/en/latest/usb-drives.html), not a single `.flatpak`.

Use Flatpak when sharing a platform and installing like an app is the feature.
Use AppImage when the artifact *being a file* is the feature.

## mise and packslip

[packslip](https://packslip.dev) can *declare* `desktop`, `icon`, and `app` resources.
The spec split is intentional: `bin` is what a package manager installs; `desktop` / `app` is what a **launcher** installs.

[`packslip install`](https://packslip.dev/docs/bootstrap/) exports declared **commands** only.
Other resources stay in metadata (it warns).

mise’s packslip backend installs man pages, completions, and skills.
It does not write XDG launchers.

Do not wait for mise to grow desktop integration.
Do not put personal GUIs in global mise `[tools]`.
A menu entry is host-global; mise versions tools per project.

An AppImage *may* install as a packslip raw executable (a command on `PATH`).
That still does not create a menu entry.
Optional: declare `desktop`/`icon` in the release for a future launcher consumer.

## Authoring

Install format is independent of toolkit.

For a small trusted utility on a Plasma/GNOME host, prefer the distro toolkit (GTK 4 / libadwaita, or Qt) so an unpackaged prefix is enough.
C++ needs `-devel` headers at *build* time; that is unrelated to whether the AppImage bundles Qt at *run* time.

Webview (Tauri, Electron) and PySide/PyQt wheels that vendor Qt behave like Flatpak-class payloads: large, ABI-sensitive, better as Flatpak if you already pay for a runtime.

During development, run from the repo.
Install to the menu only when you want it in the launcher.

Project-local `mise` tasks (`pack`, `install-xdg`) beat a new host component until several apps share a pattern.
Do not add host-wide packages or refactor host config without confirmation.

## What not to do

- Do not treat AppImage as hermetic or fully static.
- Do not full-extract an AppImage to steal a desktop file.
- Do not leave `squashfs-root` around as a second copy of the app.
- Do not use Snap as the model for your own apps.
- Do not ship personal apps as distro packages.
- Do not invent a second product root or mix control-plane paths into notes when the work is in another repo.
