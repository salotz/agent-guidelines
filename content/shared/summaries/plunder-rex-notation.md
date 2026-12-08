# Summary: Rex notation (Plunder)

Source:
https://plunder.tech/rex.html
(stub;
substance:
https://github.com/sol-plunder/rex
and
https://plunder.tech/).

Operator research thread (org silo):
`notes/threads/20261208T105500--rex-notation-plunder__thread_research_devel.org`
(`yerk://personal/salotz-org`).

## What it is

Rex (runic expressions) is a **structural tree notation**, not a language.
Same role as Lisp s-expressions: text becomes trees;
macros and languages sit on top.
It assigns no types, no evaluation, and no rune arity.

The bet: keep Lisp regularity (one parser, one formatter, one structural editor, macros on one tree)
while the surface can look like Haskell, Python, YAML, or Hoon.

Plunder is an Urbit-adjacent clean-slate OS research line
(PLAN virtual machine, Wisp, Sire, Silo, Seal).
Rex is meant to be the universal file surface for that stack.
Pre-alpha.
Haskell implementation in `sol-plunder/rex` (MIT).

## What it is not

- Superlogical / Mitchell Hashimoto **Rex** (terminal multiplexer).
  Different project.
- A programming language.
- A parser that knows what `+` or `def` means.
  Those meanings belong to Sire or whatever language is built on Rex.

## Core tree

Three conceptual forms:

- **Leaf**: word, string, or quoted form.
- **Nest**: a rune applied to children, tagged with `()`, `[]`, `{}`, or clear (no delimiters).
  Bracket type is preserved;
  meaning is downstream.
- **Juxtaposition**: two forms adjacent (`f x`, `foo(+ 3 4)`, `b"hello"`).

Tight infix, tight prefix, spaced infix, rune poems, and blocks are encodings of those three.
Fully parenthesized prefix is always valid:

```rex
(+ 3 4)
```

## Lexical rules

### Words

Alphanumeric plus `_`.
Examples: `foo`, `my_var`, `Point3D`, `42`, `0xFF`.

Numbers are not a distinct syntax atom.
`3.14` is tight infix on `.`, not a float token.

### Runes

Contiguous runs from:

```text
, : # $ ` ~ @ ? \ | ^ & = ! < > + - * / % .
```

Examples: `+`, `->`, `>=`, `|>`.
Word characters and rune characters never overlap.
That is what makes `x+y` and `:foo` parse without extra lexer rules.

The Haskell lexer still treats `;` as a rune (loosest),
even though the syntax guide dropped it so languages can use `;` as an operator.
Do not assume docs and code match.

### Multiword names

- Legal: `peer_state` (underscore) or `Point3D` (camel / Pascal).
- Illegal as one identifier: `peer-state`.
  `-` is a rune, so that is tight infix `(- peer state)`.

Old Sire examples with `add-x` are stale.

### Precedence

Fixed from the **first character** of the rune, loosest to tightest:

```text
, : # $ ` ~ @ ? \ | ^ & = ! < > + - * / % .
```

No fixity declarations.
`,` separates items;
`:` binds looser than `->`;
`.` (field access) is tightest.
A DSL cannot pick Haskell-style `infixl 6` without fighting this table.

### Whitespace is significant

- `a+b`: tight infix
- `a + b`: spaced infix (inside a nest or layout)
- `a +b`: juxtaposition of `a` with tight-prefix `+b`

Two adjacent rune characters lex as **one** rune (`a+*b` is rune `+*`).

## Grouping

Dominance:

1. Explicit nests `() [] {}`
2. Layout (poems and blocks)
3. Juxtaposition (clumps)

**Poem**: a free rune (rune followed by space, newline, close bracket, or end) opens an indent box.
Children go right of the rune column.
Same-column siblings are heirs (`? cond` / `| yes` / `| no`).

**Block**: a line ending in exactly one free rune;
indented lines are items.
Any rune, not just `:`.

**Spaced infix** groups by the character table.
Tokens between two infix runes become one child: `(a + f x + d)` → `(+ a (f x) d)`.

## Strings and comments

- **WORD**: bare identifier.
- **QUIP** (`'hello`, `'html{...}`, `'match([a-z]+)`):
  tick, then content;
  balanced brackets are absorbed.
  Lightweight domain-specific literals without reader macros.
- **TRAD** (`"..."`):
  double quotes;
  escape by doubling `"`;
  no backslash escapes at the Rex layer.
- **SLUG** (`' ` plus a line):
  line-oriented text;
  intended as docstrings that stay in the tree.
- **UGLY** (`''...''`):
  variable-width tick delimiters for arbitrary text.

Comments are tick plus a closing bracket: `')`, `']`, `'}`.
Not `;` (reserved as a potential operator).

## Pipeline (implementation)

Haskell passes:

- `Rex.Lex`: tokens
- `bsplit`: line / block boundaries
- `Rex.Tree2`: structural grouping
- `Rex.Rex`: classified IR (`LEAF`, `NEST`, `EXPR`, `PREF`, `TYTE`, `BLOC`, `OPEN`, `JUXT`, `HEIR`)
- `Rex.PrintRex`: pretty-print (claims round-trip of tree structure, not original whitespace)

`parsing.md` says the front end does not assign precedence.
The classification pass **does** group spaced infix by first-character precedence.
Read that as “no language semantics,” not “flat operator list.”

## What uses it

Rex is the notation.
Almost nothing outside Plunder consumes it.

- **Sire**: the one real language.
  Lisp/ML-ish, Rex surface, macros, types as macros.
  Open sources: [xocore-tech/PLAN `sire/*.sire`](https://github.com/xocore-tech/PLAN/tree/master/sire)
  (hitchhiker trees, JSON, HTTP, todo demo, boot, Wisp-in-Sire).
  Sample also at `sol-plunder/rex/ctx/hitch.sire`.
- **Runa**: named as a second user-facing language in the PLAN README.
  No public tree found.
- **Parsers**: Haskell [`sol-plunder/rex`](https://github.com/sol-plunder/rex);
  C [`PLAN/neorex/rex.c`](https://github.com/xocore-tech/PLAN/tree/master/neorex)
  (incomplete);
  Rex-in-Wisp is on the PLAN roadmap, not done.
- **Not Rex**: Wisp (`.lisp` PLAN assembler),
  Reaver (`.rvr` Scheme on PLAN),
  PLAN VM / Pins / Silo / Seal.
- **XOCore**: public artifact is PLANVM, not a shipping Rex app.
  axsys `RexGPU` is a name collision.

If you need an example of Rex as a *language surface*, read a `.sire` file, not the Rex README examples.

Rex does **not** require PLAN.
A scripting language or Shake-like build DSL can use Rex trees on GHC, Lua, Guile, or Python.
PLAN is an Urbit-class image VM;
see [plan-vm.md](./plan-vm.md).
Do not pick PLAN as a CPython/Lua stand-in.

## Agent notes

- Load this summary before fetching the GitHub tree for ordinary questions
  (identifiers, whitespace, strings, “is this a language?”).
- Prefer the GitHub markdown and Haskell sources over `plunder.tech/rex.html`
  (the site page is a stub).
- Cache the repo rather than re-cloning
  (personal cacher skill; typical path `github.com/sol-plunder/rex`).
- Do not mix this Rex with Superlogical Rex in notes or tooling.
- When writing Rex examples: use `_` or camelCase in names;
  treat spaces around runes as syntax;
  put language meaning (what `|` or `@` does) in the consumer, not in Rex.
- Status is research / pre-alpha.
  Docs and lexer have known drift (`;` as rune, string IR vs five-type story).
