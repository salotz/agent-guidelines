# Local development services

How to run long-lived local processes (dev servers, databases, emulators)
without colliding on TCP ports across projects.

Load this when a project needs a preview server, daemon, or other bind address
on the operator's machine.
Host-specific port numbers live in personal guidelines
(see [Local development ports](../../personal/local-dev-ports.md) when that tree is in scope).

## Layers (do not collapse)

| Layer | What it stores | Lifetime |
| --- | --- | --- |
| Host catalog | Which project owns which port *range* | Durable, operator machine |
| Project config | Expected port, namespace, how the app binds | Committed in the replica |
| Personal override | One developer's pin | Gitignored (`pitchfork.local.toml`, `.mise.local.toml`) |
| Supervisor claim | Pitchfork in-memory map plus the OS listen socket | While that daemon process is alive |
| State file | Observed `active_port` for status and proxy routing | Across CLI invocations; not an allocator |

[Pitchfork](https://pitchfork.jdx.dev/) does **not** pick a random free port.
It takes the `port` you declare, optionally **bumps** (`+1`) if that number is
already claimed or bound, and injects the result as `$PORT`.
The error `port N is reserved by daemon namespace/name` is a supervisor claim,
not a file on disk.

Do not treat `~/.local/state/pitchfork/state.toml` as a reservation table.

## Host catalog vs project

Port numbers are a **host** resource (like replica placement).
They do not belong in a portable yerk catalog.

- The host catalog (when this operator's personal tree is loaded) assigns
  **tranches** keyed by yerk project id (`personal/personal-website`).
- The project commits the **expected** port from that tranche and a
  **namespace** derived from the yerk replica id.
- Other developers (or agents on other machines) override with local files;
  they do not edit the host catalog of a machine they do not own.

Until a solver exists, allocating a tranche is handwritten:
read the catalog, take the next free block, write both the catalog and the
project `pitchfork.toml`.

## Pitchfork project recipe

Reference implementation: [`yerk://personal/personal-website`](yerk://personal/personal-website)
(`pitchfork.toml`, `mise.toml`, `contributing/development.md`).
Astro / nested `website/` layout: [Websites](./websites.md).

### Namespace

Pitchfork qualified ids are `namespace/daemon` only (one slash).
Directory-derived namespaces use the folder that contains `pitchfork.toml`,
which is the wrong identity in a yerk workspace (replica dir `master`, nested
`website/`, and so on).

Set an explicit namespace: yerk replica id with `/` written as `.`

```toml
namespace = "personal.personal-website.master"
```

Inside the project, short ids still work (`pitchfork start dev`).
From elsewhere, use `personal.personal-website.master/dev`.

Do not set the same explicit `namespace` in two checkouts that must run at once.
Worktrees need distinct namespaces (the dotted replica id already does that).

### Port

```toml
[daemons.dev]
run = "npm run dev -- --host 127.0.0.1 --port $PORT"
mise = true
port = { expect = [61000], bump = 9 }
ready_cmd = "curl -fsS --max-time 2 http://127.0.0.1:$PORT/"
```

- `expect` is the first port of the host tranche.
- `bump = 9` tries nine further ports (a 10-port tranche).
- The program **must** honor `$PORT`.
  A hardcoded listen address will not move when Pitchfork bumps.
- In Pitchfork 2.36, `$PORT` is **not** expanded in `ready_http.url`.
  Use `ready_cmd` (or `ready_port` with a template) instead.

Foreground mise tasks use the **expect** port, not `$PORT`:

```toml
[tasks.dev]
run = "npm run dev -- --host 127.0.0.1 --port 61000"
```

If bump moved the daemon, `mise run status` / `pitchfork list` shows the
resolved port.
`mise run dev` (foreground) still binds the expect port and will collide with
`mise run up` on that same number.

### Operator catalog

Expose `mise run up` / `down` / `status` rather than raw `pitchfork` in
`contributing/`.
Do not enable Pitchfork shell auto-start unless the operator asked.
Agents do not start the daemon unless asked;
they verify with a build task (`mise run build`).

### Overrides

`pitchfork.local.toml` in the same directory as `pitchfork.toml` wins.
Gitignore it.
That is the slot for a later yerk/host solver to pin a port without committing
machine-local numbers.

mise: `.mise.local.toml` for foreground tasks only.
Pitchfork overwrites `PORT` from its own `port` field;
do not expect `export PORT=…` to drive `mise run up`.

## Reverse proxy

Pitchfork can front the resolved port with a stable hostname so bookmarks
survive bumping.
That is **host** configuration (`~/.config/pitchfork/config.toml`), not a
project file.

On this operator's hosts the proxy is **HTTPS** under `.localhost`.
Use Pitchfork **automatic** hostnames (no host `[slugs]`, no absolute
paths in Bimker):

```text
https://<daemon>.<project-label>.localhost/
```

`project-label` is the git root directory name unless the project sets
`primary_label`. Nested `website/` would be `dev.master.localhost`.
[`yerk://personal/rfcs/master`](yerk://personal/rfcs/master) sets
`primary_label = "personal-rfcs-master"` →
[https://dev.personal-rfcs-master.localhost/](https://dev.personal-rfcs-master.localhost/).

`namespace` qualifies daemon ids only; it is not in the URL.
Two git roots both named `master` collide — set `primary_label` in that
project's `pitchfork.toml`.

The daemon label is configurable (`proxy = "web"` to rename,
`proxy = false` to omit). Default is the daemon id.

Host settings (HTTPS, unprivileged listener, 443 redirect via setup):

```toml
[settings.proxy]
enable = true
https = true
tld = "localhost"
port = 8443
auto_start = true
sync_hosts = false
```

Restart the supervisor after editing those settings
(`pitchfork supervisor start --force`).
On this host, stage then apply from Bimker (not from a project tree):

```sh
~/.bimker/lib/setups/pitchfork.sh
~/.bimker/lib/loaders/pitchfork-proxy.sh --dry-run
~/.bimker/lib/loaders/pitchfork-proxy.sh
~/.bimker/lib/loaders/pitchfork-register-previews.sh
```

That is a host change with sudo; agents do not run the loader.
Docs: [Port management](https://pitchfork.jdx.dev/guides/port-management.html).

## What not to do

- Copy framework defaults (`4321`, `3000`, `5173`, `8000`) as if they were unique.
- Omit `namespace` and let two yerk replicas both become `master/dev`.
- Put long port tutorials in `mise.toml` or `pitchfork.toml`
  (short *why this number* comments only).
- Treat Pitchfork bump as a host allocation policy.
  Bump is a safety net inside one tranche.
- Start daemons from an agent session unless the operator asked.
