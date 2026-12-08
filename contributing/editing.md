# Editing

As an editor you are responsible for checking the work of the author.

## Check links

All links should be checked that they are valid.

## Spelling and grammar

Spelling and grammar should be fixed where obvious.
Larger changes should request input from the author.

## Consistency

Is the usage of terms and guidelines consistent with each other?

Are there terms that should be defined in the [shared glossary](../content/shared/glossary.md)?
New or edited glossary entries must follow [salotz RFC 29](https://github.com/salotz/rfcs/blob/master/rfcs/salotz.029_glossary-format.md) ([summary](../content/shared/summaries/salotz-rfc-029-glossary-format.md)).

In **this** repository, portable guidance lives under `content/shared/` and host-specific guidance under `content/personal/` (vocabulary: “shared” / “personal”).

Is **human operator** guidance (sandboxing how-to,
host hardening patterns) under `content/operator/`,
with a local table of contents —
not mixed into agent bootloaders?

Do new cross-cutting shared topics get their own `content/shared/*.md` file plus a thin hub link (for example from `generic-agent-guidelines.md` and the root `README.md`), instead of bloating the generic hub?

Do new ecosystem-state policies (preview features, hash formats, similar time-bound defaults) get a brief entry in `content/shared/advisories.md`, not a new guideline file, unless the topic needs a full document (blob-management scale)?

Do new operator topics get a sibling `content/operator/*.md` plus links from `content/operator/README.md` and the root `README.md`?
