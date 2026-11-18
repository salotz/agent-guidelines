# Issue tracking

A specialization of the Denote directory kanban for **engineering issues** on a coding project.

One file is one issue.
The column is the directory, and the column is the only status.
The filename carries type and domain.

This is not the personal life/work board in [Org](../org.md).
Org uses a related kanban under `notes/todo/`.
Org cards may carry extra keys (including `#+state:`) that this specialization does not use.

There is no `#+state:` line on an issue card.
Open, done, and cancelled are the live vs `finished/` vs `graveyard/` columns.

## Where it lives

Tickets that belong to a coding project (wepy, yerk, and similar) live on a board *beside that project*, not in org.

Until a yerk project-folder sidecar exists, that is a `todo/` tree next to the project.

Minimal tree:

- `todo/inbox/`
- `todo/current/`
- `todo/backlog/`
- `todo/ideas/`
- `todo/finished/`
- `todo/graveyard/`

This board does not need org's other silo buckets (`journal/`, `threads/`, `ref/`, `incoming/`, `archive/`) unless the project is itself a notes silo.

A card in org may *name* a target project (a release reminder, a personal decision).
That card is not a project issue.
Do not implement target-repo features from org notes.

Org thread `20261117T162600` and idea `20261117T162800` record this split.

Resolve org with yerk (`yerk://personal/salotz-org`) when you need the life/work board.
Do not guess the on-disk path.

Org in-silo references (the *other* board, not this schema):

- Schema: `notes/ref/20260913T160000--denote-schema__ref_pim_map.org`
- Template: `notes/ref/20260913T160100--issue-note-template__ref_pim.org`
- Columns: `design/decisions/007-todo-board-columns.md`
- `needs` / `waiting_on` (and org-only `state`): `design/decisions/011-issue-needs.md`

This specialization keeps `#+needs:` and `#+waiting_on:`.
It does not keep `#+state:`.

## What is not the store

These are not the authoring store for project issues:

- GitHub or GitLab Issues
- Issues on the product git DAG (`refs/heads/*`, git-issue, git-bug objects)
- Kata, Beads, Dolt, Plane, Linear, or another product database
- A `yerk issue` command
- Bidirectional forge sync
- A second issue number besides the Denote identifier
- The org life/work board

Forge tickets can be a **publish target** after grooming.
See [Publishing to a forge](#publishing-to-a-forge).

## Board layout

Columns are directories.
The type keyword in the filename must match the column.

- `inbox/`: Unreviewed issues. Keyword `inbox`. Default landing for new cards.
- `current/`: Urgent issues. Keyword `todo`. Keep this column small.
- `backlog/`: Committed, capacity-groomed work. Keyword `backlog`.
- `ideas/`: Uncommitted ideas. Keyword `idea`.
- `finished/`: Completed work kept for history. Keyword `finished`.
- `graveyard/`: Cancelled or will not do. Keyword `graveyard`.

The board root directory (`todo/`) is not itself a type.

Completed work does not go in `graveyard/`.
Cancelled work does not go in `finished/`.

Status is the column.
Do not duplicate it in front matter.

Org has a second buffer, `notes/incoming/`, for *any* note kind.
That is not part of this specialization.
Do not add `incoming/` here unless the project is a mixed notes silo.

## Card format

Each card is an Org-mode file with a Denote name.
Front matter must match the filename.

### Filename

```text
IDENTIFIER--TITLE__KEYWORDS.org
```

Example:

```text
20261117T162800--short-title__inbox_devel.org
```

- Identifier: `YYYYMMDDTHHMMSS`.
  Unique on the board.
  Stable link target.
  Never reuse.
- Title: slug from the human title (hyphenated, lower case).
- Keywords: underscore-separated.
  Type first, then one domain.
  Prefer a short list.
  Query with `_todo`, `_inbox`, `_idea`, and so on.

Signatures (`IDENTIFIER==SIG--…`) are for org journal day ordinals.
They are unused on issue cards.

### Front matter

Required Denote keys: `title`, `date`, `filetags`, `identifier`.

Optional extras. Omit the line when empty.

- `#+needs:`: RFC 016 list.
  Comma-separated Denote identifiers this card waits on (other cards).
  Example: `#+needs: 20261009T213500,20261023T103500`
  Identifiers contain no commas, so do not switch the separator to `:`.
  Strip optional spaces after commas on parse.
  One line. No Org continuation.
- `#+waiting_on:`: External wait reason (a person, a date, an upstream release that is not another card).
  Prose, one line.
  Independent of `#+needs:`.
  Adding or removing `#+needs:` does not set or clear this line.

Do not write:

- `#+state:` (or `waiting` as a state)
- `#+blocked:`, `blocking`, `blocks`, `blocked-by`
- Priority, opened/due, epic, or external fields
- Property drawers
- A Status / Outcome / Context / Work / Log skeleton
- A parallel issue number

Blocked is derived and view-only.
A card is blocked if at least one `#+needs:` id is live (`inbox/` / `current/` / `backlog/` / `ideas/`), missing, or invalid (file not under the board's `todo/`).
Settled ids (`finished/` / `graveyard/`) do not count.
Reverse edges are derived: any note whose `needs` lists this identifier.

Soft links stay in the body as `[[denote:IDENTIFIER][title]]`.
Related-but-not-gating is not `needs`.

`#+filetags:` must match the filename keywords (`:inbox:devel:` ↔ `__inbox_devel.org`).
Domain is a tag, not a body field.

### Example

```org
#+title:      Short title
#+date:       [2026-11-17 Tue]
#+filetags:   :inbox:devel:
#+identifier: 20261117T162800
#+needs:      20261009T213500,20261023T103500
#+waiting_on: MSU confirms they will contract

Prose, checklists, links. No required sections.
```

### Closed routing

- Completed: move to `finished/`, keyword `finished`.
- Cancelled or will not do: move to `graveyard/`, keyword `graveyard`.

Do not add `#+state: done` or `#+state: cancelled`.

### Body

Title plus whatever prose is needed.
No required headings.

Useful contents:

- What the work is
- Pointers (target project, yerk id, plan path, forge URL, code paths)
- Checklists when they help
- Denote links to related cards

Do not recap a plan that lives in the target repo.
Name the plan path instead.

## Collecting and filing

New cards start in `inbox/` unless a specific column is chosen.

Typical sources: code `TODO` / `FIXME`, existing GitHub issues, discussions, notes, threads, roadmaps.

Rules when turning a pile of sources into cards:

- One concern per file.
  Split laundry lists.
- Drop duplicates.
  Keep a short provenance line in the body.
- Mint a new unique identifier per file.
  Start from wall-clock `YYYYMMDDTHHMMSS`.
  When writing many files in one pass, increment the timestamp so ids do not collide.
  Check existing filenames on the board first.
- Match filename, `#+identifier:`, `#+title:`, `#+filetags:`, and directory.
  The type keyword must match the column.
- Omit empty optional keys.
  Do not invent fields.
  Do not write `#+state:`.
  Do not copy GitHub labels into this schema.
  A GitHub number, if known, belongs in the body as a link, not as a second id.

Do not put a large harvest into `current/` (keep that column small).
Use `ideas/` only for uncommitted speculation.
Use `backlog/` only for work that is already committed.

If a source item is not issue-shaped (a journal dump, a design essay), leave it off the board.

Fresh `inbox/` cards are unreviewed.
They are not ready work.
Grooming (context, splits, retitles, column moves, `#+needs:`) happens before anything is treated as committed.

[Ready work batch](../work-processes/ready-work-batch.md) scans org `current/` and `backlog/` only.
It does not file project issues.

## Publishing to a forge

For a collaborative public project, local files are still the authoring store.

1. Author and groom locally as Denote files.
2. Push one way to GitHub Issues after grooming.
3. After that push, GitHub is the team coordination store for that project.
   Further issue context comes from the GitHub API.
4. Harvest from GitHub is an input to filing, not a replica loop.

Bidirectional sync is out of scope.
Do not dual-write while drafting.

Internal-only projects may never push to a forge.

Wepy is the first public dogfood of this path.

## Sidecar storage

Not required to use a board.

Intended shape for per-project issues:

- Live as yerk *project* sidecar data, orthogonal to any replica working tree.
- Durability is a folder snapshot (object-storage push/pull), not a database and not Litestream.
- A helper may later fetch, compare local vs remote, and stop on conflict.
- A local index is optional.
  Any Denote-kanban tree can grow one.
  Filing a card must not require a database.
- Yerk may later report that a sidecar is dirty.
  It does not become the tracker.

Pijul as the issue-repo VCS is an idea, not a requirement.
Do not treat object storage as a Pijul remote unless that host exists.

## Agent habits

- Confirm the board root (a per-project `todo/`, not org `notes/todo/`) before writing project issues.
- Project tickets do not go in org unless the card is personal work *about* the project, not a project issue.
- Stop after filing into `inbox/` unless asked to groom, publish, or implement.
- Do not write `#+state:`.
- Do not invent a tracker, a database, or forge-first authoring.
- When implementing from a card, follow [Work processes](../work-processes/) in the *target* replica, not in org.

## Related

- [Projects](./): this folder (cross-project conventions).
- [Org](../org.md): personal notes silo; life/work board, not this tracker.
- [Ready work batch](../work-processes/ready-work-batch.md): consume ready org cards.
- [Host layout](../host-layout.md): `~/tree` domains; org lives under admin.
- [Work processes](../work-processes/): standing procedures on this host.
