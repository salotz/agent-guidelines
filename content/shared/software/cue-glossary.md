# Glossary (CUE)

Terms for [Developing with CUE](./cue.md).
Not the shared agent-guidelines [glossary](../glossary.md).

Format: [salotz RFC 29](https://github.com/salotz/rfcs/blob/master/rfcs/salotz.029_glossary-format.md)
([summary](../summaries/salotz-rfc-029-glossary-format.md)).
CUE's module system is modeled on Go, not Python; see the developing guide for that comparison.

## cue.mod

See [cue.mod directory](#cuemod-directory).

## cue.mod directory

Directory at the [module root](#module-root) that holds the [module file](#module-file) and, when used, the [local module file](#local-module-file).

Deprecated children `pkg`, `usr`, and `gen` are the old in-tree copy of dependencies.
Do not use them in new modules.

Also called **cue.mod**.

## definition

A CUE field whose name starts with `#` (for example `#AbsUnixPath`).
It is a schema or constraint, not exported data.

House schema [packages](#package) are mostly definitions plus [hidden](#hidden-field) `_examples`.

## deps

The `deps` field in the [module file](#module-file).
It pins required [modules](#module) by [module path](#module-path) plus major version.

Every [replace](#replace) target must also appear here, including transitives, or CUE 0.17.1 ignores the replace.

## file

A `.cue` source file.

It is a storage unit, not the import unit.
With a [package clause](#package-clause) it is one fragment of a [package](#package).
Without one it is a [standalone file](#standalone-file).

Not a Python module (`foo.py`).

## hidden field

A field whose name starts with `_`.
It is not exported and is not part of the public schema.

Use for helpers and for `_examples` fixtures that `cue vet` unifies.

## import path

How a [package](#package) is named in `import`.

Shape: `<module-path>/<subdir>:<package-name>`.
Omit `:<package-name>` when it equals the last path element.

Always imports the whole package.
There are no relative imports.

## instance

The evaluation of a [package](#package) at a directory.

CUE may include same-named files from that directory up to the [module root](#module-root).
House modules do not rely on that spanning.

Not a Python object instance.
For a concrete datum that satisfies a [definition](#definition), say it unifies with that `#Type`.

## language version

The `language.version` field in the [module file](#module-file).
It is the CUE language the sources are written for, not the `cue` CLI pin.

House RFC trees: language `v0.17.0`, CLI `0.17.1` in `mise.toml`.

## local-module.cue

See [local module file](#local-module-file).

## local module file

`cue.mod/local-module.cue`.
Development-time [replaces](#replace) only.
Never published.
Does not change the [module file](#module-file).

The filename is singular, not `local-modules.cue`.
Mutate with `cue mod edit --replace` / `--drop-replace`.
Gitignore it in house modules.

## main module

The [module](#module) whose root contains the directory where `cue` was invoked.

Replaces and deprecated `cue.mod/pkg` (do not use) apply here, not in published dependencies.

## module

A versioned collection of [packages](#package), identified by [module path](#module-path) plus major version.

Closest analog: a Python distribution / `pyproject.toml` project, or a Go module.
Not a Python module (one file).
Not automatically a git repository; one repo may hold many CUE modules.

## module cache

Host store under `$CUE_CACHE_DIR` (zips and extract trees keyed by path and version).

Not a supported install hook.
Do not plant trees there.

## module file

`cue.mod/module.cue`.
Declares [module path](#module-path), [language version](#language-version), and [deps](#deps).

Published with the [module](#module).
Create with `cue mod init`, not by hand.

## module path

Canonical name of a [module](#module), domain-qualified (for example `salotz.info/unix`).

Prefix of [import paths](#import-path) inside the module.
`deps` keys include the major (`salotz.info/unix@v0`).

## module root

Directory that contains `cue.mod/`.

May be a subdirectory of the git root (RFC convention: `schemas/` under the RFC directory).
`cue vet` / `cue fmt` / `cue mod` run from here.
A [replace](#replace) target is this directory, not a nested [package](#package) folder.

## module.cue

See [module file](#module-file).

## package

CUE files that share a [package clause](#package-clause) and are loaded together.
They unify; order does not matter.

The import unit.
Usually one directory.
A nested directory is a different package.

Not a Python package (a directory tree of modules).
House rule: one package per directory, name matches the directory, no ancestor spanning.

## package clause

The `package <name>` line at the top of a [file](#file).

`<name>` is a CUE identifier (not `033_dirshape`).
When it is not the last element of the [import path](#import-path), importers write `:name`.

## replace

An entry in the [local module file](#local-module-file) that binds a required [module](#module) to a local directory or another module version.

Field name: `replaceWith`.
The target must itself be a [module root](#module-root).

Also called a module replace.

## replaceWith

See [replace](#replace).

## standalone file

A [file](#file) with no [package clause](#package-clause).

`cue` can evaluate it.
Nothing can import it.
Do not ship reusable schemas this way.
