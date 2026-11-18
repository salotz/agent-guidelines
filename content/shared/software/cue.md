# Developing with CUE

House practices for **standalone CUE modules**: layout, naming, imports, local replaces, and schema authoring.

Distilled from the [salotz RFC](https://github.com/salotz/rfcs) CUE trees
([`external/`](https://github.com/salotz/rfcs/tree/master/external) and RFC `schemas/` directories, including [RFC 033 dirshape](https://github.com/salotz/rfcs/tree/master/rfcs/salotz.033_dirshape)).
Not a CUE language tutorial.
Does not replace [Software Guidelines](./guidelines.md) (comments, git, tests) or upstream CUE docs.

Load this when creating, reviewing, or consuming CUE modules.

## Scope

**In:** reusable schema and constraint modules; one or many modules inside a git repository; local development without an OCI registry.

**Out:** CUE as an ad-hoc config file with no `package` clause and no `cue.mod`; generating Kubernetes or other tool-specific encodings; reimplementing `cue mod` (MVS, registries, the module cache).

Current house pins (RFC trees): CUE CLI `0.17.1`, `language.version: "v0.17.0"`.
Bump both together when a project moves.

## Vocabulary versus Python

CUE reuses the words *module*, *package*, and *file*.
They do **not** mean what they mean in Python.
If you import Python habits into CUE layout, you will put `cue.mod` in the wrong place, use relative imports, or treat a `.cue` file as the import unit.

Official CUE terms: [Modules, packages, and instances](https://cuelang.org/docs/concept/modules-packages-instances/),
[CUE modules reference](https://cuelang.org/docs/reference/modules/).
CUE's module system is modeled on **Go** modules, not on Python packaging.

### File

A `.cue` source file.

In Python, a `.py` file *is* a module (`import foo` loads `foo.py`).
In CUE, a file is only a storage unit.
With a `package` clause, it is not importable by itself; it is one fragment of a package.
Without a `package` clause, it is a **standalone file**: `cue` can eval it, but nothing else can import it.

Reusable work always has a `package` clause.
Do not ship schema libraries as standalone files.

### Package

All CUE files that share a `package` name and are loaded together.

CUE unifies those files (order does not matter).
A package usually lives in **one directory**.
The import unit is the package, not a file and not a definition.

In Python, a package is a *directory tree* of modules (`foo/bar/baz.py`, often with `__init__.py`).
Nested directories stay the same package family (`import foo.bar`).

In CUE, a nested directory is a **different package** with a longer package path.
There is no `__init__.py`.
There are no relative imports (`from . import sibling` does not exist).
Intra-module imports use the **full module path**.

CUE also allows more than one package name in one directory, and can unify same-named packages from a directory up to the module root (an *instance*).
Do not use either of those.
House rule: **one package per directory**, package clause matches the directory name, no ancestor spanning.

A CUE package clause is an identifier.
It cannot be `033_dirshape`.
When the last path element is not a valid identifier, pick a real name (RFC schemas use `schemas`) and import with a `:package` suffix.

### Module

A versioned collection of packages released and distributed together.
The module root is the directory that contains `cue.mod/`.
Identity is a **module path** (domain-qualified) plus a major version (`salotz.info/unix@v0`).

This is the closest analog of a Python **distribution** / `pyproject.toml` project / wheel, or a Go module.
It is **not** a Python module (one file).
It is **not** automatically a git repository.

A git repo may contain many CUE modules.
RFC `external/` is exactly that: each spec is its own module so it can be lifted into its own repository later.
`cue.mod` sits at the module root, which may be a subdirectory of the git root
(RFC convention: `rfcs/salotz.<nnn>_<short>/schemas/cue.mod`).

Python `site-packages` is an environment install.
CUE resolves packages through `deps` in `cue.mod/module.cue`, an OCI registry (`CUE_REGISTRY`), and `$CUE_CACHE_DIR`.
Local checkouts use `replaceWith` in `cue.mod/local-module.cue` (see [Local replaces](#local-replaces)).

### Instance

In Python, an instance is an object of a class.

In CUE, an instance is the **evaluation** of a package at a directory (including same-named files toward the module root, if you let that happen).
Do not say "instance" when you mean a concrete value that unifies with a `#Type`.

### Import path

A package's import path is:

```text
<module-path>/<subdir-relative-to-module-root>:<package-name>
```

If `<package-name>` equals the last path element, omit `:package-name`.

```cue
import "salotz.info/unix/path"

import dirshape "salotz.info/rfcs/033_dirshape:schemas"
```

Python `from pkg.mod import Name` selects an object.
CUE `import` always brings in the **whole package**; then you reference fields (`path.#AbsUnixPath`, `dirshape.#LayoutSpec`).
Alias the import when several packages are named `schemas`.

Major version (`@v0`) may be omitted in import paths when `module.cue` makes the major unambiguous.

### Definition versus field

- `#Type`: a **definition**. Schema / constraint.
  Not emitted by `cue export`.
  Closest Python analog: a type used as a spec, not a runtime value.
- Regular field (`name: value`): data that unifies and can export.
- `_hidden`: not exported, not part of the public schema.
  Use for helpers and for `_examples` fixtures.

House schema modules are almost entirely `#Type` definitions plus `_examples`.

### Closest mapping (short)

- Python file / module (`foo.py`): CUE file (not an import unit once it has `package`)
- Python package (directory tree): not 1:1; CUE package is one directory
- Python distribution / project: CUE **module**
- Python `pyproject.toml` / `go.mod`: `cue.mod/module.cue`
- Python `from . import x`: **forbidden** in CUE
- Python class instance: not a CUE instance; use "value" or "unify with `#Type`"

## Standalone module layout

A module is a directory with `cue.mod/module.cue`.
Initialize with `cue mod init`, not by hand:

```sh
cue mod init salotz.info/<name>@v0
```

### Single-package module

Package files sit at the module root.
Package name matches the last element of the module path when that element is a valid identifier.

```text
http/
  cue.mod/module.cue    # module: "salotz.info/http"
  http.cue              # package http
```

Import: `salotz.info/http`.

`mime` and `semver` in RFC `external/` follow this.

### Multi-package module

One subdirectory per package.
File named after the package.

```text
unix/
  cue.mod/module.cue    # module: "salotz.info/unix"
  path/path.cue         # package path
  fstab/fstab.cue       # package fstab
  varsets/posix/posix.cue
```

Import: `salotz.info/unix/path`, `salotz.info/unix/varsets/posix`.

Use this when one spec has natural sub-areas (`unix`, `git`, `url`, `std`).
Do not dump unrelated packages into one module so they can share a git folder.
Sibling modules in one repo are fine.

### RFC schema module

The RFC directory holds prose and assets.
The CUE module root is `schemas/`.

```text
rfcs/salotz.033_dirshape/
  README.md
  schemas/
    cue.mod/module.cue    # module: "salotz.info/rfcs/033_dirshape"
    schemas.cue           # package schemas
```

Import: `salotz.info/rfcs/033_dirshape:schemas`.
The `:schemas` suffix is required because the last path element is not the package name
(and would not be a legal package identifier anyway).

Third-party specs that RFCs cite live under `external/`, each as its own module.
RFC schemas **import** those modules; they do not copy the types.

When an RFC constrains directory layout, import RFC 033 (`#LayoutSpec`) and keep content types beside the layout in the same package.
See [RFC contributing](https://github.com/salotz/rfcs/blob/master/contributing/README.md).

### Upstream spec versions in the tree

CUE module versions (`deps: { "…@v0": { v: "v0.0.1" } }`) are not the same as **upstream document versions**.

Keep a Changelog encodes upstream 1.1.0 as a package subdirectory (`keep-a-changelog/1.1.0/`) inside module `keepachangelog.com/keep-a-changelog`.
Do not fold that number into the CUE module path.

## Module paths

- Domain-qualified.
  Original work: `salotz.info/<topic>` or `salotz.info/rfcs/<nnn>_<short-name>`.
- Third-party encodings: prefer the upstream domain when you own the encoding of that spec
  (`keepachangelog.com/keep-a-changelog`, `github.com/numtide/prj-spec`, `specifications.freedesktop.org/basedir`).
- Lowercase ASCII, `/`-separated.
  See the [modules reference](https://cuelang.org/docs/reference/modules/) for character rules.
- `deps` keys always include the major (`salotz.info/unix@v0`).
  House `module:` fields currently omit `@v0`; do not invent a second spelling in one module.

## Schema authoring

Practices taken from the RFC modules (especially `external/unix`, `external/git`, RFC 028, RFC 033).

### Types

- Public surface is `#Type` definitions.
- Closed enumerations: a `#NameNames` list, then `#Name: or(#NameNames)`.
- String form versus decomposed record: `#URL` (string) and `#URLStruct` (fields).
  Do not overload one name for both.
- Constrain with `&`, `=~`, and `if` guards.
  Open a struct with `...` only when future keys are part of the contract (dirshape layout metadata).
- Hidden helpers (`_tokenPattern`) for composed regexes; keep them next to the types they serve.

### Examples as tests

Put positive fixtures in a hidden `_examples` struct in the same package.
`cue vet` unifies them; a failing unify fails vet.

```cue
_examples: {
	abs:  #AbsUnixPath & "/home/salotz/tree"
	home: #HomeRelativePath & "~/tree/personal"
}
```

These are the unit tests for a schema module until a project adds a real test suite.
Keep them positive and small.
Do not export them.

### Files and comments

- One `.cue` file per package until a split is forced by size.
- File preamble: what the package is, what it is not, and a link to the spec.
  Do not paste upstream option lists; [source comments](./guidelines.md#source-comments) still apply (comment **above** code, no same-line comments).
- Import aliases when the package name is generic (`schemas`) or collides.

### Do not re-encode

If `salotz.info/unix/path` already has `#AbsUnixPath`, consume it.

```cue
import unixpath "salotz.info/unix/path"

#AbsolutePath: unixpath.#AbsUnixPath
```

Same for RFC-to-RFC imports (`004_nexps`, `027_env-nexps`, `033_dirshape`).

## Dependencies

Declare every imported module in `cue.mod/module.cue` `deps`, including modules you only need because a **replace** targets them.

Placeholder versions (`v0.0.1`) are fine while nothing is published.
`cue mod tidy` / `cue mod get` own that file for published modules.
Users should prefer `cue mod get path@version` over `cue mod edit --require`.

```cue
module: "salotz.info/git"
language: {
	version: "v0.17.0"
}
deps: {
	"salotz.info/unix@v0": {
		v: "v0.0.1"
	}
}
```

Intra-module imports still use the module path (`salotz.info/url/common` from `salotz.info/url/email`), never `../common`.

## Local replaces

Without a registry, the official way to point a dependency at a checkout is `replaceWith` in `cue.mod/local-module.cue` (CUE v0.17+).

The file is **not** `local-modules.cue`.
It is development-time only.
It is never published.
It does not change `module.cue`.

Do not hand-edit it.
Use `cue mod edit`:

```sh
cue mod edit --replace salotz.info/unix@v0=../unix
cue mod edit --drop-replace salotz.info/unix@v0
```

`--replace` is a single string.
Multiple dependencies means multiple invocations.

That writes:

```cue
deps: {
	"salotz.info/unix@v0": {
		replaceWith: "../unix"
	}
}
```

Replacement may be:

- a relative directory (`./`, `../`)
- an absolute host path
- another module version (`example.com/fork@v0.1.0`)

The target directory must itself be a CUE module (it has `cue.mod/module.cue`).

How-to: [Replacing a dependency with a local directory](https://cuelang.org/docs/howto/replace-a-dependency-with-a-local-directory/).

### House replace policy

- Gitignore `cue.mod/local-module.cue` per module (`cue.mod/.gitignore`).
  Relative in-repo replaces are still gitignored in the RFC trees so a later adapter can rewrite them.
- Point `replaceWith` at the **module root** (the directory that contains `cue.mod`), not at a package subdirectory.
  RFC 028 → dirshape is `../../salotz.033_dirshape/schemas`, not the RFC directory above it.
- List every replaced module in the main `module.cue` `deps`.
  CUE 0.17.1 **ignores** a replace for a transitive module unless the main module also requires it.
- Do not commit host-absolute paths.
- An install adapter (package manager, repo tooling) should shell out to `cue mod edit --replace`, not generate CUE by hand.

### What not to use instead

- Do not revive `cue.mod/pkg`, `cue.mod/usr`, or `cue.mod/gen`.
  Mixing those with `deps` for the same import is `ambiguous import`.
- Do not plant trees in `$CUE_CACHE_DIR`.
  That cache is not a supported hook.
- Do not put filesystem paths in import statements.
  Imports stay portable names; only `replaceWith` (or a registry) binds a name to bytes.

Offline vet with in-repo replaces:

```sh
CUE_REGISTRY=none cue vet ./...
```

## Tooling

Run these from the **module root** (the directory that contains `cue.mod`):

```sh
cue vet ./...
cue fmt ./...
```

Give each module its own `mise` `*:vet` / `*:fmt` tasks with `dir = "<module-root>"` so the module can move to its own repository without rewriting a monolith task.
See RFC [`external/mise.toml`](https://github.com/salotz/rfcs/blob/master/external/mise.toml).

Useful `cue mod` commands:

- `init`: create `cue.mod/module.cue`
- `get` / `tidy`: deps and fetch (need a registry unless everything is replaced)
- `edit --replace` / `edit --drop-replace`: mutate `local-module.cue`
- `edit --require` / `--drop-require`: mutate `module.cue` (tools; prefer `get`)
- `publish` / `mirror` / `registry`: OCI transport, not required for local schema work

`language.version` in `module.cue` is the **language** the sources are written for.
It is not the CLI pin.
Pin the CLI in `mise.toml` (`cue = "0.17.1"`).

## Checklist for a new standalone module

1. `cue mod init <module-path>@v0` in the intended module root.
2. Set `language.version` to the house language version.
3. Add package file(s) with `package <name>` matching the directory (or `schemas` for RFC `schemas/`).
4. Put public types in `#Definitions` and fixtures in `_examples`.
5. For each import, add `deps` and, for local checkouts, `cue mod edit --replace <path>@v0=<module-root>`.
6. Gitignore `cue.mod/local-module.cue`.
7. `cue fmt ./...` and `CUE_REGISTRY=none cue vet ./...`.

## Related

- [CUE glossary](./cue-glossary.md)
- [Software hub](./README.md)
- [Software guidelines](./guidelines.md) (comments, tests)
- [CUE modules reference](https://cuelang.org/docs/reference/modules/)
- [Modules, packages, and instances](https://cuelang.org/docs/concept/modules-packages-instances/)
- [Replace a dependency with a local directory](https://cuelang.org/docs/howto/replace-a-dependency-with-a-local-directory/)
- [RFC contributing (CUE layout)](https://github.com/salotz/rfcs/blob/master/contributing/README.md)
