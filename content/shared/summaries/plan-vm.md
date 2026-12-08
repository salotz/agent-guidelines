# Summary: PLAN virtual machine (Plunder)

Source:
https://plunder.tech/plan.html
(stub);
https://github.com/xocore-tech/PLAN
(`spec/SPEC.txt`, `spec/Plan.hs`, `README.md`, `ROADMAP.md`, `doc/primop.tex`);
older user docs:
https://github.com/deathtothecorporation/plunder-docs
(called “Pallas” there).

Operator thread:
`notes/threads/20261208T105500--rex-notation-plunder__thread_research_devel.org`
(`yerk://personal/salotz-org`).

## What it is

PLAN is a **frozen combinator ISA** and a **value model**, not a Lua/CPython-style bytecode VM.

Acronym: Pins, Laws, Apps, Nats.
Evaluation is lazy graph reduction (supercombinator style), in-place, to weak head normal form.

It is the computational substrate under Plunder / XOCore PLANVM.
Goals are Lisp-machine / Urbit-class: orthogonal persistence, code-as-data, content-addressed distribution, zero host dependencies, performance in the GHC/OCaml/Scheme ballpark.

## Value model

Every value is one of:

- **Nat**: unbounded natural.
  Bytes/strings are nats, not a separate type.
- **Law**: `{name arity body}`.
  A named function (supercombinator).
- **App**: `(f x)`.
  Unsaturated closure or thunk.
- **Pin**: `<x>`.
  Wrapper used as DAG link, identity, and snapshot/hash boundary.

## Primitives

Current calling convention (shared with XPLAN): pinned `0` is always arity 1.

- mk_pin
- mk_law
- plan_case (dispatch on pin / law / app / nat)

Everything else (arithmetic, IO) is either laws, **jets** (recognize a law and run native code with the same semantics), or **XPLAN** impure ops.
PLAN is the mode where unlawful ops crash.

In-tree specs still drift (`SPEC.txt` vs `Plan.hs` vs 2023 plunder-docs).
Do not treat one file as the frozen ABI.

## PLAN vs XPLAN

- **PLAN**: tiny, lazy, pure, meant to freeze.
- **XPLAN**: same reducer, extra effects.
  Roadmap still calls XPLAN an unorganized dumping ground.

A production PLANVM (amd64 assembly) is an **image runtime**: multi-terabyte mmap of executable plus snapshots, copying GC, per-thread PLAN stacks.
Haskell is still required for seeds, Sire UX, and speed (`ROADMAP.md`).

## Language tower (not the VM)

- **Wisp**: tiny Lisp macro-assembler.
  Builds PLAN values.
  Not Rex.
- **Sire**: user language with **Rex** surface, macros, modules, property/types.
  Exists as `.sire` in PLAN.
  Still Haskell-hosted.
- **Runa**: planned nicer Haskell-like language.
  Not built.
- **Reaver**: Scheme on PLAN (`.rvr`).
  Not Rex.
- **Rex**: notation only.
  Independent of PLAN.
  You can parse Rex and interpret trees on another host.

## What it is good for

- Persistent FP images and first-class functions on disk/network.
- Content-addressed large heaps.
- One ISA for many FP languages, if they compile to laws.
- Event-sourced “cogs” / self-upgrading kernels, if that is the product.

## What it is not

- An embeddable scripting VM (no Lua-style C API, no small object model, no process/file stdlib).
- A build system.
- A finished third-party host.

## Agent notes

- Do not recommend PLAN as a CPython/Lua replacement for Unix scripting or Shake-like builds.
- Steal **Rex** (trees + macros) if a homoiconic DSL is the need;
  host it on GHC/Shake, Lua, Guile, or Python.
- Pins/jets/cogs are Urbit-shaped persistence and acceleration, not FFI.
- Name collision: Superlogical Rex (terminal) is unrelated;
  axsys `RexGPU` is almost certainly unrelated.
