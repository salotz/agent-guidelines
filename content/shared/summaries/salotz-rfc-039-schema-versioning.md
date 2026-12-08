# Summary: salotz RFC 039 — Schema Versioning

Source:
https://github.com/salotz/rfcs/tree/master/rfcs/salotz.039_schema-versioning

## Overview

Wire `apiVersion` for documents and API resources, **not** product versions.

Form: `group/generation` (`wumpus/v1alpha1`, `yerk/v1`, `apps/v1`).
Examples in the RFC use a fictional product **wumpus**.

| Generation | Channel | Compatibility |
| --- | --- | --- |
| `vNalphaM` | alpha | None. New schemas start here. |
| `vNbetaM` | beta | Breaks should bump `M`. |
| `vN` | stable | Promise. Breaks → `vN+1` (usually via alpha). |

`N` and `M` ≥ 1. No `v0`, no bare `v1`, no `v1alpha`.

## Do not conflate

| Surface | Scheme |
| --- | --- |
| Product / binary | RFC 002 `B.R.G` (start `0.0.0`) |
| Document `apiVersion` | this RFC |
| CUE/Go module major | `@v0` / `@v1` |

`M` is a schema identity (incompatible replacement), not a feature clock.
Additive optional fields keep the same `apiVersion`.
Consumers that need a new feature check field presence or product version (RFC 002), not a higher generation.

CUE types: module `salotz.info/rfcs/039_schema-versioning` (`#APIVersion`, `#APIVersionStruct`).

## See also

- [CLI and application patterns](../software/cli-applications.md)
- [RFC 002 Growth Versioning](./salotz-rfc-002-growth-versioning.md)
