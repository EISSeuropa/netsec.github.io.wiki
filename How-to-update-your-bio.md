# How to update your bio in the directory

Your bio on <https://netsec-cost.eu/people.html> can be updated at
any time. The change goes live within a week of submission, after a
one-glance human review.

The mechanism is the same form you used to join in the first place:
**re-submit it**. The sync job recognises you by email address and
merges your new submission into your existing entry rather than
creating a duplicate.

> *This works for affiliation, position, bio text, keywords, social
> links, headshot — anything you supplied on the original form. It
> does **not** touch your formal leadership role (Action Chair, WG
> Leader, etc.), which is recorded separately and survives any
> re-submission.*

## The process, in 30 seconds

1. Go to the public **[join the network form](https://netsec-cost.eu/people.html#join)**. *Tip:* the **`+` button**
   in the directory toolbar at the top of the page is a quick
   jump to the form.
2. Use the **same email address** you used the first time.
3. Fill in **every field again** — including the ones you don't
   want to change. The form has no "leave unchanged" affordance;
   blank fields are treated as deliberate deletions. The unchanged
   data has to be re-typed.
4. Submit. The weekly sync (Monday 05:15 UTC) picks up the new
   submission, opens a pull request on the repository, and a
   maintainer merges it after a one-glance review.
5. Your card updates within a week. Your home-page leadership card
   (if you have one) updates on the next page load, courtesy of the
   live-refresh JavaScript.

## Common patterns

### Updating your affiliation

A new institution, a promotion, a department change. Re-submit
the form with the new affiliation in the *Affiliation* field. The
*Position* field can hold a job title where relevant ("PhD
Researcher", "Senior Lecturer", "Visiting Fellow"). Keep them
distinct: institution in *Affiliation*, role in *Position*.

### Adding or replacing your headshot

Upload the new image at the form's photo field. The sync job
will:

- Download the new image,
- Resize to 600 px wide if necessary,
- Re-encode to JPEG at quality 82,
- Save to `assets/images/people/<your-slug>.jpg`,
- Replace the previous file in the same commit.

If you want to **remove** your photo entirely without replacing it,
that's harder than the form alone can do — see *Manual edits* below.

### Updating your bio paragraph

The *About yourself* field on the form maps to your card's bio
paragraph. Keep it to 100–150 words; longer texts get truncated in
some directory views. Markdown is **not** rendered — plain prose
only.

### Adding social-media links

The form has dedicated fields for ORCID, LinkedIn, X / Twitter,
Bluesky, and Mastodon. Use full URLs (with `https://`). The card
renders these as small brand-coloured icons, in the order listed.

### Changing your Working Group(s)

You can add WGs by ticking new boxes on the form. You **cannot**
remove a WG via the form — WG memberships are union-merged, never
subtracted, to prevent accidental clearing. To leave a WG, see
*Manual edits* below.

## When re-submission is not the right move

Two situations call for a manual repo edit instead of a form re-
submission, both rare:

- **You want your entry deleted entirely.** A form re-submission
  cannot delete. See the [admin guide on directory removal](https://github.com/EISSeuropa/netsec.github.io/blob/main/docs/admin-guide.md#removing-a-member-at-their-request) — email the
  Action Chair or the site maintainer with the request.
- **You want to remove a WG, a social link, or a photo.** The form
  cannot blank a previously-set value. Either email the maintainer
  to do a manual edit, or open a pull request against `data/bios.json`
  yourself if you're comfortable with git.

In both cases the change is in your hands — *manual* doesn't mean
*difficult*, just *not through the form*.

## A footnote on leadership roles

If you hold a formal leadership role (Action Chair, WG Leader /
Co-Leader, Grant Awarding Coordinator, Science Communication
Coordinator), that role is **preserved across form re-submissions**.
It comes from the seed data in the repository, not from anything
you supplied on the form, and the merge logic specifically protects
it. So you can update your bio, photo, or affiliation freely — your
leadership card on the home page will keep displaying the right
role.

*(The May 2026 fix that put this guarantee in place: PR #52.)*

---

*Last reviewed: 2026-05-21 by AL*
