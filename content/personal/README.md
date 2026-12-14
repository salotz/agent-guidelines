# Personal Guidelines

Operator- and host-specific guidelines for this repository's author.

These specialize the [shared](../shared/) guidelines with host paths,
shell/config layout,
and skills that assume a particular machine setup.

Do not treat this tree as portable project defaults.
Load it when working on this operator's hosts or when personal context is explicitly in scope.

## Contents

- [Getting Started](./getting-started.md):
  install personal context on a host (`~/.agents/AGENTS.md`) and point agent harnesses at it.
- [agents_md_template.md](./agents_md_template.md):
  drop-in bootloader for host-local agent context (`~/.agents/AGENTS.md`).
- [Personal information](./personal-info.md):
  preferred username and how it shows up in codetags and plan folders.
- [Work processes](./work-processes/):
  standing procedures when host context is loaded.
  [New work](./work-processes/new-work.md) (plan-execute, plan Q&A, owner plan index)
  and predefined processes such as [Ready work batch](./work-processes/ready-work-batch.md).
  Pointer at [work-process.md](./work-process.md) for old links.
- [Org](./org.md):
  personal notes silo and digital work board (`yerk://personal/salotz-org`).
- [Projects](./projects/):
  lifecycle conventions beside a coding project
  (not the `~/tree/…/projects` domain folder).
  Currently [issue tracking](./projects/issue-tracking.md)
  (Denote kanban; column is status; no `#+state:`).
- [Shell Configuration and Bimker](./shell-and-bimker.md):
  bimhaw-managed shell config and the `~/.bimker` host configuration repo.
- [Host Layout](./host-layout.md):
  domain trees under `~/tree` and related path conventions (extends salotz RFCs 22–26).
- [Local development ports](./local-dev-ports.md):
  host TCP tranche catalog (`~/.bimker/lib/configs/yerk/ports.toml`) for Pitchfork and similar daemons.
- [Android, Flutter, and eink](./android-flutter-eink.md):
  Dart/Flutter, standard Android, and Boox-class eink apps
  (shared host SDK, named AVDs, pitchfork emulator loop).
- [Linux desktop GUI apps](./linux-desktop-apps.md):
  host lanes for this operator (Flatpak, AppImage+XDG, `~/.local/opt`);
  portable rules in [shared](../shared/software/linux-desktop-apps.md).
- [skills/](./skills/):
  personal agent skills (e.g. remote repo cacher, android-flutter-eink).

## Relationship to shared

Always follow [shared](../shared/) first.
Files here only add host-specific paths and procedures.
Where both apply, shared standards win on portable behavior;
personal wins on concrete locations and install/config mechanics for this operator.

## Relationship to operator docs

Human-facing patterns for sandboxing agent CLIs (PATH wrappers, landrun, loud bypasses) live under [operator/](../operator/).
Those docs generalize design decisions that may be recorded in a host bunker such as bimker (`design/architecture`, `design/decisions`).
Personal files here remain agent-oriented host facts;
read `content/operator/` (in this repo) when *you* are implementing or reviewing sandbox controls.
