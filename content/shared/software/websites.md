# Websites

How to add a static site to a project (preview servers, ports, nested `website/` trees).

Load this when the work is an Astro (or similar) site — in addition to [Software](./) process docs and [Local development services](./local-dev-services.md).

Reference implementations:

- Whole-project site: [`yerk://personal/personal-website`](yerk://personal/personal-website)
- Nested site in a library replica: [`yerk://personal/cranefly-wepy`](yerk://personal/cranefly-wepy) (`website/` inside the `website` replica)
- Nested site next to prose: [`yerk://personal/rfcs`](yerk://personal/rfcs) (`website/` in `master`)

## Placement

A site is either the **whole project** or a **nested app** beside other products.

| Shape | When | `pitchfork.toml` lives |
| --- | --- | --- |
| Repo root is the site | Personal/marketing site, no sibling library | Project root |
| Nested `website/` | Docs or landing page next to a library, RFC tree, or other product | The `website/` directory |

Do not put a second hook manager, Python toolchain, or Sphinx build inside the nested site unless that site owns those tools.
Git hooks stay at the **repository** root.

The Pitchfork **namespace is the yerk replica id**, with `/` written as `.`.
It is not the inner folder name.

Examples:

- `personal/personal-website/master` → `personal.personal-website.master`
- `personal/cranefly-wepy/website` → `personal.cranefly-wepy.website`
- `personal/rfcs/master` with a nested `website/` folder → `personal.rfcs.master`

Two checkouts that must run at once need distinct namespaces.
The dotted replica id already does that.
Do not omit `namespace` and let two replicas both become `master/dev`.

## Do not copy the source documents

If the site renders existing repo Markdown (README, `rfcs/`, `info/`), **load those files**.
Do not duplicate them under `src/content/`.

Copying drifts from the canonical tree and makes editors update two places.
Use a glob (`import.meta.glob('../../../rfcs/**/*.md')`) or an Astro loader whose `base` is the source directory.
Rewrite in-repo links to site routes; leave http(s) links alone.

Markdoc (or another authored-for-the-site format) is fine when the site **owns** the pages (blog posts).
That is a different collection from the project's RFC or library docs.

## Tooling

Pin **Node** and **Pitchfork** in the site's `mise.toml`.
Use **npm** as the language package manager (lockfile committed).
Document the happy path in `contributing/development.md`, not as a tutorial inside `mise.toml`.

Typical tasks:

| Task | Role |
| --- | --- |
| `mise run host-tool-check` | `.bootstrap/host-tool-check` only |
| `mise run preload` | `npm install` (and `hk install` only if this tree owns hooks) |
| `mise run dev` | Foreground Astro, **expect** port hardcoded |
| `mise run up` / `down` / `status` | Pitchfork daemon; operator catalog, not raw `pitchfork` |
| `mise run build` | What agents use to verify |
| `mise run preview` | Serve `dist/` on the expect port |

Bootstrap is still [project bootstrapping](../project-management-and-tooling.md#bootstrapping-a-project):
`.bootstrap/host-tool-check` plus `host-tools.conf` (usually `git` and `mise` required).
Then `mise install` and `mise run preload`.

Sandbox-friendly env in `mise.toml`:

```toml
[env]
NPM_CONFIG_CACHE = "{{config_root}}/.local/npm-cache"
ASTRO_TELEMETRY_DISABLED = "1"
```

Home `~/.npm` and `~/.config/astro` are often not writable in agent sandboxes.
Gitignore `.local/`.

## Ports and Pitchfork

TCP ports are a **host** resource.
Do not use framework defaults (`4321`, `3000`, `5173`).

1. Read the host catalog (on this operator's machines: [Local development ports](../../personal/local-dev-ports.md) → `~/.bimker/lib/configs/yerk/ports.toml`).
2. Take the next free 10-port tranche.
3. Write the catalog **and** the project's `pitchfork.toml` `port.expect`.
4. Foreground `mise run dev` binds the expect port.
   Daemon `up` may **bump** inside the tranche via `$PORT`.
   The program must honor `$PORT`.

Pitchfork 2.36 does not expand `$PORT` in `ready_http.url`.
Use `ready_cmd` (for example `curl -fsS --max-time 2 http://127.0.0.1:$PORT/`).

`mise run dev` and `mise run up` collide if both bind the expect port.
That is expected.
Do not start the daemon unless the operator asked.
Agents verify with `mise run build`.
Do not fall back to background `astro preview` / `nohup` when Pitchfork
state is sandbox-denied — that steals the expect port from `mise run up`.
On this operator's hosts the grant is `goose-examol` (Pitchfork XDG config
and state); a **new** sandboxed session is required after a profile edit.

Full layer rules: [Local development services](./local-dev-services.md).

## Agent-facing files

Nested sites get their own small `AGENTS.md` and `README.md`.
Point at `contributing/development.md`.
State the namespace, preview URL
(`https://dev.<hyphenated-namespace>.localhost/`), and expect port in one line each.
Do not paste the port tutorial into `pitchfork.toml` (short *why this number* comments only).

## GitHub Pages

If the live URL is a **project** Pages path (`https://org.github.io/repo/`), set Astro `base` to that path prefix and usually `trailingSlash: 'always'`.
Local loopback preview should not ship that `base` until you are actually deploying there — it prefixes every asset.

Custom domain / apex: drop `base` (use `/`).
Do not keep both a path prefix and an apex domain.

Agents do not trigger deploy workflows unless asked.

## Docs chrome

Layout taste for documentation sites (Starlight and similar).
Navigation completeness is in [Software Documentation](./documentation.md#every-published-page-is-in-the-primary-nav).

### Splash vs docs

The **splash / marketing landing** stays the framework default:
centered, wide measure (Starlight splash is about `67.5rem`).

Do **not** apply the docs column to the splash page.
A left-aligned 80–90ch column on a hero page looks like a broken landing.

**Docs, tutorials, and reference** use a readable measure of about **80–90 columns**.
`ch` is the right CSS unit (width of `0` in the current font).
With a sidebar present, **left-align** that column.
Leftover viewport width is a gutter, not a reason to stretch body prose.

### Wide widgets

Do not widen the whole content column because one widget is cramped
(code with side annotations, a wide table).

Keep prose at the measure.
Let **that widget** use the leftover margin
(for side annotations: code stays ~90ch, notes fill out to the right rail).

### Sidebar folding

Collapsing the **whole left nav** so the main column grows is useful.

Collapsing every nav **group** by default is a different control and usually the wrong one.
Do not turn on group-collapse as a substitute for a fold-the-rail control.

Do not fold the right-hand “On this page” rail unless the operator asks.
A half-folded TOC is worse than a full one.

### Controls look like controls

Actions meant to be clicked (hero links, module backlinks) need a
**button or outlined box**, not bare text.

Once the control is already a link, do not add extra label noise
(for example an “OVERVIEW” suffix).
Muted underline plus hover accent is enough.

In-page anchors must be visible: use CSS `:target` highlighting so the
current fragment is obvious after a click.

### Landing copy

Do not rewrite operator-authored splash copy (tagline, feature cards, titles)
unless asked.
Layout, hrefs, and chrome are fair game when the task is the site.

## What not to do

- Scaffold `npm create astro` defaults onto port 4321 on a shared host.
- Copy RFC or library Markdown into `src/content/` “so Astro can see it”.
- Set Pitchfork `namespace` to the inner folder (`website`) when the yerk replica is `master`.
- Enable Pitchfork shell auto-start, or run the host Pitchfork proxy loader, from an agent session.
- Put bootstrap tutorials in `package.json` or `mise.toml`.
- Publish a page that is missing from the primary sidebar
  (see [Software Documentation](./documentation.md#every-published-page-is-in-the-primary-nav)).
- Apply the docs column (narrow, left-aligned) to the splash landing.
- Stretch all prose to fill the viewport because one widget needed width.
