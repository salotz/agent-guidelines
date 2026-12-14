# Linux desktop GUI apps (this host)

Standing host addendum.
Load [shared Linux desktop GUI apps](../shared/software/linux-desktop-apps.md) first.
This file only adds lanes and paths for this operator's machines.

Do not install host packages or edit Bimker unless the operator asked.

Research thread (org notes, not this repo):
Denote `20261210T141100` in `yerk://personal/salotz-org`
(`notes/threads/`, keywords `_thread`).

## Lanes on this host

- Distro: openSUSE Tumbleweed / Plasma.
- Third-party GUIs: Flatpak.
  Bimker already documents PATH wrappers in [`docs/flatpak-cli.md`](/home/salotz/.bimker/docs/flatpak-cli.md).
- CLI tools: mise + packslip.
  Not 150 MB Electron apps.
- Apps you build: AppImage (or a prefix) plus XDG overlay, as in the shared guide.
  Flatpak/Flathub later if the app should share a runtime and update like a store app.

New prefixes go under RFC 24 [`~/.local/opt/<app>/`](/home/salotz/.local/opt), not `$HOME/opt`.
`$HOME/opt` (`PROGRAMS_DIR`) still holds older tarball apps (kitty, Godot, …).
Do not invent a third opt root.

[bimdesk](/home/salotz/.bimker/design/architecture/desktop-intent.md) launches by `.desktop` id.
A GUI that never installs a desktop file will not show up in Super-key launch.

Autostart (if ever needed) is already noted in org
Denote `20260925T114856` (Free Desktop): `$HOME/.config/autostart/`.

## Display

Plasma is Wayland.
Smoke-test GUIs from kitty (or another terminal in the graphical session), not from eat/shpool unless you import `systemctl --user show-environment`
(`WAYLAND_DISPLAY`, `XAUTHORITY`, `XDG_RUNTIME_DIR`).

Tumbleweed GLib 2.90 no longer ships `libgthread-2.0.so.0`.
Qt from PyPI still links it.
A symlink `libgthread-2.0.so.0` → host `libglib-2.0.so.0` on `LD_LIBRARY_PATH` is a known workaround for wheels, not a reason to bundle GLib.

## Scratch demo

Ephemeral pack/extract/XDG experiment, not a product and not a host installer:

[`~/scratch/qt-appimage-demo`](/home/salotz/scratch/qt-appimage-demo)

`sh pack.sh`, `sh run.sh`, `sh install-xdg.sh` (pattern extract).
Do not promote it into Bimker.
