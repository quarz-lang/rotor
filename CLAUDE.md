# Working on rotor

A cog of Quarz (github.com/quarz-lang/quarz): its rules apply here.
Code, comments, commit messages and the docs are in English.

## Layout

- `Cog.toml` (`module = "Rotor"`), `src/` (declarations only),
  `test/*_test.qz` (`require "test"`, Test::Case), README.md, LICENSE.
- Depends on pg (`PG`, its main branch). To develop against a local
  checkout of pg, write `Cog.local.toml` (ignored by git):
  `[patch]` / `PG = { path = "../quarz-pg" }`. CI uses pg's main, as
  users do: a rotor change that needs a pg change waits for the pg PR.
- The schema is generated at compile time by `static def`s (Quarz's
  docs/14); queries are `Quoted` blocks translated to SQL.
- A function added to `Rotor::SQL` for query blocks also gets its bare
  form, a `private def self.` of the `extension Kernel` in
  `Rotor::Compare` (a function, found bare in every query block,
  quarz-lang/quarz#885) that the translator takes as the `Rotor::SQL`
  one (as `now`, #75, #105); the
  older ones (`like`, `ilike`, `not_nil`, `lower`, `upper`) stay as they
  are.

## Before committing

```sh
quarz check
quarz test              # interpreted
quarz test --release    # compiled
quarz test --doc        # the doc comments' examples
quarz doc --check
```

Use a `quarz` built from Quarz's main (`cargo build --release` there).
The tests that need a server (test/repo_test.qz) use pg's `PG::Testing`:
`PG_TEST_URL` when it is set (CI's `postgres:16` service sets it), else a
throwaway cluster; the others need none.

## What to load, and when

The rules about commits, pull requests and issues are the same in every
Quarz repository and are in skills: load the skill before the activity,
every time. The bullets after the table are the rules that cannot wait
for a skill to be loaded; they do not replace one.

| When | Skill |
|---|---|
| a branch's first commit; opening, describing or updating a pull request (a rebase, a force-push, a changed body); asking for a review, doing one or receiving its findings; marking a pull request ready; after one is merged or closed | `pull-requests` |
| filing an issue; recording a decision on one; finding a bug outside the pull request's scope | `issues` |
| starting or waiting for a long command (tests, builds, CI) | `long-jobs` |

- Work on a branch. Every pull request opens as a draft, as soon as the
  branch has its first commit, and its diff is reviewed by an agent
  other than its author before it leaves draft; it leaves draft only
  when that review, every local check above and CI have passed, and
  from then on every change is reviewed before it is pushed. Fix the
  findings that need no decision from the user; keep the ones that do,
  go on, and ask about them together when the work is done. When two
  review rounds of one pull request have each found a soundness hole,
  stop patching and report the holes and the options to the user.
- A bug found while implementing or reviewing that is outside the pull
  request's scope is filed as an issue that says which pull request
  found it, not fixed in that pull request nor left in a comment.
- Stage files by explicit path. A commit message says what changed and
  why. No `Claude-Session:` line in a commit message, no Claude session
  URL in a pull request's description.
- When a pull request is merged or closed, remove what it left behind at
  once (its worktree, its branches, the scratch directories):
  `pull-requests`, section 6.
- Never print secrets (passwords, tokens).
  Leave credential commands to the user (`! command`) unless they ask.
- The cog defines no version constant (`Foo::VERSION`): its version is
  `Cog.toml`'s, and a fetched cog's is its tag's (Quarz's docs/10).
