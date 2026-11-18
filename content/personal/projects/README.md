# Projects

Conventions that apply across this operator's [projects](../../shared/glossary.md#project):
lifecycle models that sit beside a repo, not inside the personal notes silo.

This folder is not the `~/tree/…/projects` domain directory.
That path is a host-layout bucket for free-form work ([Host layout](../host-layout.md)).
Here, "project" is the glossary object: a self-contained unit of work and content, usually a repository.

These files are host-specific standing docs, like [Org](../org.md).
They are not portable product defaults and not a software-factory design.

## What belongs here

Specializations of ideas that also appear in org, rewritten for a *coding project*.

The first of these is issue tracking:
the Denote directory kanban, specialized so the column is the only status
(no `#+state:`), living beside the project, with optional one-way forge publish.

Later entries would be other lifecycle pieces that are not a single project's `design/` and not a work-process loop.

## What belongs elsewhere

- The personal notes silo and its life/work board: [Org](../org.md)
- Session loops (plan-execute, ready-work batch): [Work processes](../work-processes/)
- On-disk trees under `~/tree`: [Host layout](../host-layout.md)
- Portable authorship, tests, commits: [shared software guidelines](../../shared/software/)

If a rule is only true inside `salotz.org`, it stays in that repo (schema note, ADRs).
This folder does not fork those docs.
A specialization may drop fields org still uses.

## Contents

- [Issue tracking](./issue-tracking.md):
  Per-project engineering issues as a Denote kanban.
  Column is status.
  Filing and one-way forge publish.
  Sidecar storage.

## Related

- [Org](../org.md)
- [Work processes](../work-processes/)
- [Host layout](../host-layout.md)
- [Personal guidelines](../)
