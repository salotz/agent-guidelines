# Software

Guidelines for authorship, maintenance, and documentation of software projects.

Load these when the work is software (implementation, review, tests, project docs)—in addition to [Generic Agent Guidelines](../generic-agent-guidelines.md).

## Contents

- [Guidelines](./guidelines.md):
  process and authorship (git hygiene, codetags, comments, commits, branching, tests, coverage)
- [Documentation](./documentation.md):
  structure software docs with [Diátaxis](https://diataxis.fr/) (tutorials, how-to guides, reference, explanation);
  every published page is in the primary nav
- [CLI UX](./cli-ux.md):
  interaction design (help, output, errors, flags; clig.dev)
- [CLI and application patterns](./cli-applications.md):
  product shape for shippable CLIs (layers, config/catalog, env, identity, resources, versioning, release)
- [Developing with CUE](./cue.md):
  standalone CUE modules (module vs package vs file, layout, `replaceWith`, schema authoring)
- [CUE glossary](./cue-glossary.md):
  CUE module/package/file terms for that guide (not the shared agent glossary)
- [Local development services](./local-dev-services.md):
  Pitchfork, port tranches, `$PORT`, and how not to collide across projects
- [Websites](./websites.md):
  Astro (or similar) sites: nested `website/` vs whole-project, load existing Markdown, mise/npm, Pitchfork namespace from the yerk replica, docs chrome (splash vs column, fold the rail not the groups)

### When the artifact is a CLI

Load **both** [CLI UX](./cli-ux.md) and [CLI and application patterns](./cli-applications.md), plus process/docs above.
UX is how the tool feels in a terminal; application patterns are how it is structured, configured, versioned, and released.

### When the artifact is a Linux GUI

Load [Linux desktop GUI apps](./linux-desktop-apps.md).
That is delivery and install (AppImage, Flatpak, XDG), not toolkit choice.
Host lanes (which store this machine already uses) are in personal guidelines when that context is loaded.
