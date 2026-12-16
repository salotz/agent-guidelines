# Local development ports (this host)

Host catalog and allocation procedure for TCP ports used by local daemons.

Portable behavior (Pitchfork namespaces, `$PORT`, bump, mise tasks, proxy):
[Local development services](../shared/software/local-dev-services.md).

## Catalog file

Handwritten reservation table:

[`~/.bimker/lib/configs/yerk/ports.toml`](~/.bimker/lib/configs/yerk/ports.toml)

Tracked in Bimker.
**Not** yerk config.
**Not** staged to `~/.config/yerk`.
`lib/setups/yerk.sh` must not link it.
Nothing reads it automatically yet (no yerk subcommand, no Pitchfork hook).
Agents and humans read and edit it.

Policy origin: org thread `20261208T123800`.

## Pool

Above this kernel's ephemeral range (`32768–60999`):

- start `61000`
- end `65535`
- default tranche **10** ports, aligned on a multiple of 10

Grow a reservation by extra tens, or a whole hundred for a cluster.

## Allocate a tranche

1. Read `ports.toml`.
2. Take the next free 10-port block after the highest `end` (or a hole, if you
   are sure).
3. Add a `[[reservation]]` with yerk **project** id (`domain/name`, no replica).
4. Commit that Bimker change with the project `pitchfork.toml` that consumes it.
5. Do not refactor the catalog format unless Bimker is the active project and
   the operator asked.

Example row:

```toml
[[reservation]]
id = "personal/cranefly-wepy"
start = 61010
end = 61019
```

Then in that project's `pitchfork.toml`:

```toml
namespace = "personal.cranefly-wepy.website"  # replica id, "/" → "."
port = { expect = [61010], bump = 9 }
```

Foreground `mise run dev` uses `61010`.

## Current reservations

Read the file; do not copy this table as source of truth.
At time of writing:

| Yerk project | Tranche | Typical daemon |
| --- | --- | --- |
| `personal/personal-website` | 61000–61009 | `personal.personal-website.master/dev` |
| `personal/cranefly-wepy` | 61010–61019 | `personal.cranefly-wepy.website/dev` (Astro site under `website/`) |
| `personal/rfcs` | 61020–61029 | `personal.rfcs.master/dev` (Astro site under `website/` in `master`) |

## Pitchfork on this host

Settings template (copied once, not a symlink):
[`~/.bimker/lib/configs/pitchfork/config.toml`](~/.bimker/lib/configs/pitchfork/config.toml).
Live file `~/.config/pitchfork/config.toml` also holds `[namespaces]`
(host paths from `pitchfork-register-previews.sh`).

Apply DNS/CA/443 and systemd --user with
[`lib/loaders/pitchfork-proxy.sh`](~/.bimker/lib/loaders/pitchfork-proxy.sh)
(occasional; after reboot or a pitchfork upgrade).

Runtime state (not a catalog): `~/.local/state/pitchfork/`
(supervisor claims, `state.toml`, logs, proxy CA).

Sandboxed goose (`goose-examol`) may read/write those two trees
(bimker ADR 0031). Existing sessions do not pick that up until restart.

Reverse proxy is **on** (HTTPS, `tld = localhost`, automatic names).
This replica: [https://dev.personal-rfcs-master.localhost/](https://dev.personal-rfcs-master.localhost/).
Agents still do not run the proxy loader (host DNS/CA/sudo).

## Agent rules

- Before choosing a listen port, read `ports.toml`.
- Never invent `4321` / `3000` / `5173` for a new project on this host.
- Match namespace to the yerk replica you are in (`yerk lookup .`).
- Propose the Bimker catalog edit explicitly;
  the operator already asked for this file to be the reservation table.
- Do not start Pitchfork daemons unless asked;
  prefer `mise run build` to verify a site.
