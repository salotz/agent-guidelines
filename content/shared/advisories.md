# Advisories

Standing, brief policy on ecosystem-state choices.

These are not full guidelines and not this repository's ADRs (`design/decisions/`).
They capture a default so agents do not re-litigate a preview, hash format, or similar fork on every task.

Load this file with the shared baseline.
Follow an advisory unless the operator overrides it for that task.

Each entry is the decision plus enough constraint to act.
Do not expand these into essays here.

If the choice is host paths or install mechanics, it belongs under `content/personal/` instead.
If the topic needs a real guideline (blob storage, git authorship), give it its own shared document.

## How to add an advisory

Add a `##` section named for the choice, not the product announcement.

Keep:

- Decision: the default agents must follow
- As of: ISO date
- Do not: the easy mistakes
- Revisit when: the trigger to rewrite or drop the entry

Newest or most load-bearing entries can sit near the top.
Drop or rewrite an entry when the revisit trigger is met; do not keep a graveyard of expired advice.

## Git object format (SHA-256)

- Decision: Keep SHA-1 as the object format for real repositories.
- As of: 2026-12-08

GitHub's public preview lets you choose SHA-256 only when creating a repository.
Git 3.0 will default new repositories to SHA-256 later, with no date.
SHA-1 and SHA-256 repositories cannot interoperate: no push or fetch across them, and no in-place conversion.

Use SHA-1 for any repository that will have history, collaborators, CI, package consumers, submodules, or mirrors.

A throwaway GitHub repository is fine for testing tooling.
Do not convert existing repositories.

- Do not choose SHA-256 in GitHub's new-repository form for real work.
- Do not run `git init --object-format=sha256` for real work.
- Do not treat GitHub preview support as ecosystem readiness (libraries, GUIs, 40-hex scripts, and other forges still lag).
- `git clone` copies the remote's format; that is expected.

Optional: pin `init.defaultObjectFormat` to `sha1` so a future Git 3.0 `git init` cannot surprise you.

Revisit when Git 3.0 is out and the forges and libraries in actual use handle 64-character object IDs without special cases.

See:

- [GitHub changelog (2026-12-03)](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)
- [GitHub: About SHA-256 repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-sha-256-repositories)
- [git init `--object-format`](https://git-scm.com/docs/git-init#Documentation/git-init.txt---object-formatltformatgt)
