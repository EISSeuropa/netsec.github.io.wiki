# Decisions log

A lightweight running record of substantive decisions taken by the
Action — the kind of decision that future members might re-litigate
without this page.

## How to write a decision entry

Use the following format, adding new entries to the **top** so the
most recent is always first:

```markdown
## YYYY-MM-DD · Short title

**Context.** Why this came up. One paragraph.

**Decision.** What was decided. One sentence if possible.

**Rationale.** Why this and not the alternatives. Two or three
sentences.

**Who decided.** Core Group / MC plenary / Chair / WG Leader, plus
initials of people in the room if it was a small meeting.

**Revisit when.** A trigger that would make this worth revisiting
(e.g. *"if monthly form submissions exceed 50"*) or a date.
```

Decisions do **not** need to be perfectly worded. A two-sentence
entry written the same week is worth ten times a polished entry
written six months later.

## When to log a decision

Anything where:

- We chose A over B and both were credible.
- We are likely to be asked "why did we do it this way?" later.
- A new member might reasonably want to reopen the question.

Examples that **belong** here:

- Choosing a website hosting model.
- Choosing not to run analytics on the public site.
- Choosing how the directory handles consent.
- Choosing dates for plenaries when alternatives existed.
- Choosing a WG meeting host.

Examples that **do not** belong here:

- Routine operational tasks (those are [How-tos](How-tos)).
- Discussions that did not converge on a decision yet
  (those are [meeting notes](Meetings)).
- Personal-data matters (those belong in private channels).

## Entries

## 2026-05-20 · Branch & tag protection via GitHub rulesets

**Context.** The repo had grown to the point where a single
catastrophic operation — force-pushing `main`, deleting `main`,
re-pointing a published release tag — could quietly undo Deliverable
D1 with no audit trail to recover from. Standard branch protection
on `main` was overdue.

**Decision.** Two GitHub rulesets are now active on the repository:

- **`protect-main`** (default branch). Restricts deletions and
  force-pushes (no bypass); requires a pull request before merging;
  requires linear history; requires the four CodeQL status checks
  to pass; requires conversation resolution; restricts merge
  methods to squash. **Bypass: Repository Admin role**, so
  `scripts/release.sh` can push the changelog-promotion commit
  directly while everything else routes through PR + CodeQL.
- **`protect-release-tags`** (tags matching `v*`). Restricts
  deletions, updates, and non-fast-forward updates. **No bypass for
  anyone, including admins.** Release tags are immutable once
  published; to correct a mis-tagged release the ruleset must be
  temporarily disabled from the UI.

**Rationale.** Routine flow is unaffected — PR, CodeQL, squash-merge
exactly as before. The only "new" friction lands on the catastrophic
side: force-push and tag-rewrite are not possible by accident, not
even for admins on `protect-release-tags`. The bypass on
`protect-main` keeps the release pipeline working without weakening
the protection for everyone else. The Admin-role keying of the
bypass also adds a useful invariant: anyone who can cut a release
has explicit, named permission for it.

**Implications for handover.** The release-cutter needs the repo
`Admin` role (not `Maintain`), and any automation PAT needs
`Administration: read+write`. Both are now first-class items on the
admin handover checklist in
[`docs/admin-guide.md`](https://github.com/EISSeuropa/netsec.github.io/blob/main/docs/admin-guide.md#handover-checklist)
and PDF Section 06.

**Who decided.** Site maintainer (AL), in consultation with Action
Chair.

**Revisit when.** If contributors find the `protect-main` flow too
restrictive in practice (unlikely, given the bypass), or when we
move to a multi-admin model and want to revisit the bypass-actor
list. Tag protection should not be relaxed.

## 2026-05-20 · Adopt Semantic Versioning from v1.0.0

**Context.** The repository had no formal release process. Every
substantive bit of work landed on `main` and shipped immediately
through GitHub Pages, with no human-friendly milestone marker. As
the Action grows and external collaborators land, this would make
it hard to point at a specific state of the deliverable.

**Decision.** From now on, the repository follows [Semantic
Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) starting at
`v1.0.0`. The convention is documented in the [Versioning section
of README.md](https://github.com/EISSeuropa/netsec.github.io/blob/main/README.md#versioning)
and the per-release notes in
[`CHANGELOG.md`](https://github.com/EISSeuropa/netsec.github.io/blob/main/CHANGELOG.md).
For a deliverable that is a website + directory + documentation
pack rather than a software library:

- **MAJOR** (`x.0.0`) — foundational reset of scope, identity, or
  platform. Rare.
- **MINOR** (`1.x.0`) — a big new project: a new top-level page,
  a new pipeline, a new locale, a new top-level feature. Default
  for substantive work.
- **PATCH** (`1.0.x`) — bug fixes, copy edits, content refreshes,
  small UX tweaks.

**Rationale.** Three pulls in this direction: (1) clarifying for
the MC and external evaluators what "the current version" means;
(2) giving the documentation pack a canonical state to refer back
to; (3) making it cheap to compare releases via the GitHub
`/compare/v1.0.0...HEAD` URL pattern.

**Who decided.** Site maintainer (AL), in consultation with Action
Chair.

**Revisit when.** If contributors find the convention unclear, or
when we reach a point where the docs-PDF version axis and the
repo-release version axis should consolidate. Likely at the next
MAJOR.

## 2026-05-20 · Three-surface documentation split

**Context.** The Action has accumulated three places where
documentation might live: the public website (netsec-cost.eu), the
`docs/` folder in the repository, and this new Wiki. Without
guidance, content drifts and duplicates.

**Decision.** Three distinct surfaces, three distinct audiences:

- `netsec-cost.eu` — the world, polished and multilingual.
- `docs/` — site maintainers and admins, technical reference.
- This Wiki — NetSec members and MC reps, working knowledge.

**Rationale.** Each surface has a different edit gate, audience,
and tone. Forcing everything through the same channel slows the
fast-moving content (member FAQ) and cheapens the canonical
content (the public site). The three-way split keeps each surface
fit for its purpose. Documented on the Wiki [Home page](Home).

**Who decided.** Site maintainer (AL), in consultation with Action
Chair.

**Revisit when.** If members consistently report not knowing where
to find something; or after the first year, when there is enough
content on each surface to evaluate the split empirically.

---

*Last reviewed: 2026-05-20 by AL*
