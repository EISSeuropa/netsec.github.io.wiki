# Decisions log

A lightweight running record of substantive decisions taken by the
Action, the kind of decision that future members might re-litigate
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

## 2026-10-17 · The bios sync places a new keyword under its suggested theme

**Context.** Since [#2006](https://github.com/EISSeuropa/netsec.github.io/pull/2006) the data shape check fails while any member carries a keyword with no research theme. Every bios-sync PR that brought a new keyword then sat red until someone placed it by hand, seven keywords on [#2026](https://github.com/EISSeuropa/netsec.github.io/pull/2026) and five on [#2030](https://github.com/EISSeuropa/netsec.github.io/pull/2030) in one week.

**Decision.** `sync-bios.py` writes `suggest_theme`'s pick into `data/keyword-aliases.json` and lists each placement in the PR body. A keyword with no close theme stays unthemed, and the gate still holds that PR.

**Rationale.** The bios-sync PR is merged by hand, so a placement listed in its body is reviewed before it lands, which answers the worry that kept #2006 from editing the taxonomy automatically. Keeping the gate strict was the alternative, at the cost of a manual step on most sync PRs. Downgrading the gate to a warning was rejected because it brings back the silent gap that [#1955](https://github.com/EISSeuropa/netsec.github.io/issues/1955) closed.

**Who decided.** Maintainer (AL), in [PR #2034](https://github.com/EISSeuropa/netsec.github.io/pull/2034).

**Revisit when.** A wrong placement reaches `main` unnoticed, or the shared-word guess (which puts "Quantum key distribution policy" under Foreign policy through "policy") misplaces more keywords than it places well.

## 2026-10-08 · The 44px target-size check is required to merge

**Context.** *Every control clears 44px* measures every tappable control on the eight pages that carry them, at 375px and 1280px. It ran on PRs from August but could fail without blocking a merge, and on 26 and 27 September ten PRs merged with it red. Each failure was a real undersized control, found afterwards by reading check results by hand ([#1920](https://github.com/EISSeuropa/netsec.github.io/issues/1920)).

**Decision.** The check is a required status check in the `protect-main` ruleset, so a PR with a control under 44px cannot merge. It reports on every PR: when nothing rendered changed, its first step passes without starting a browser.

**Rationale.** A check that may fail is ignored within a day, and 44px is the documented floor for touch controls with no other enforcement. It had 32 green runs in a row over the 11 days before promotion, against the three weeks the issue proposed. A required check must report on every PR or a PR outside its scope waits forever, so the paths filter became a file-list step inside the one job. That was chosen over a second "satisfy" workflow, which would have to be kept in step with the first.

**Who decided.** Maintainer (AL), in [PR #2005](https://github.com/EISSeuropa/netsec.github.io/pull/2005) and the ruleset change that followed.

**Revisit when.** The check fails without a real undersized control behind it, such as a Chrome or server start-up failure. Then fix `scripts/measure.mjs` or take the check out of the ruleset until it is reliable again.

## 2026-10-05 · News is added by PR, and the issue publisher is removed

**Context.** Since June an issue labelled `news` could be turned into a news item by the `news-publish` workflow, so that someone without git access could post news. A CI audit found it had never run: no issue had carried the label, and every news item since had been added to `data/news.json` by PR. The 2026-09-26 entry on open calls had counted on it for `Type: Call` items.

**Decision.** The workflow, its script and the `news` label are removed. News items, calls included, are added to `data/news.json` by PR, as `docs/news-publishing.md` describes.

**Rationale.** Keeping it cost little at run time but meant maintaining a script, its tests, an issue format and a page of documentation for a path nobody used. A call is still one news item with `type: "call"` and a `homeUntil`, so the open-calls decision stands without it.

**Who decided.** Maintainer (AL), in [PR #1962](https://github.com/EISSeuropa/netsec.github.io/pull/1962).

**Revisit when.** Someone without git access, such as a WG lead or the EISS office, needs to post news regularly. The removed workflow can be restored from git history.

## 2026-10-03 · Place names typed as keywords are dropped, and the regions filter owns geography

**Context.** The research-regions filter (2026-06-04 entry below) gave the Directory a geographic axis, and `drop_keywords` in `data/keyword-aliases.json` was added in #1701 to remove country names such as Ireland and Ukraine that members typed into the keyword box. Eleven other place names had been placed in themes instead, among them India, Latin America, Western Balkans and Middle East, ten of them under Foreign policy and diplomacy. For five members a place name was their only route into that theme, which is part of why it matched 38 of the 88 members with keywords.

**Decision.** Every keyword that names a place, and nothing else, is listed in `drop_keywords`. A keyword that names a place and a topic, such as *Black Sea security* or *Russia-Ukraine war*, stays and is themed by its topic.

**Rationale.** The audit found that every holder of the eleven place names already set the matching research region, so dropping them loses no information a visitor can filter on. Leaving them themed would have kept the rule applied unevenly, with Ukraine dropped and Western Balkans kept. The cost is that the place no longer appears as a pill on the member's card, and the region filter is the only place it shows.

**Who decided.** Maintainer (AL), on an audit of all 256 keywords taken in the session, in [PR #1954](https://github.com/EISSeuropa/netsec.github.io/pull/1954).

**Revisit when.** Members start typing sub-national places or areas the eight regions cannot express, such as the Arctic or the Sahel, often enough that a finer region list is wanted.

## 2026-10-03 · Research themes rebalanced, and Theory and methods renamed

**Context.** The 2026-06-04 entry set a revisit trigger of one theme coming to dominate the distribution. By October two had: Security and defence matched 39 of the 88 members with keywords and Foreign policy and diplomacy 38, so neither chip narrowed the Directory much. An audit found the larger theme held keywords that belong elsewhere, such as the drone and sensing keywords and *European security*, the most used keyword, and that conflict keywords were spread over Peace, Transnational and War. *Theory and methods* drew half its 24 members from subject areas: International relations, History and law.

**Decision.** Keywords move to the theme that names their subject. Drones, sensing and military innovation go to Cyber and emerging technology, *European security* to European and transatlantic security order, and civil wars, separatism, political violence and their neighbours to War, military history and armed conflict. *Theory and methods* is renamed *Disciplines, theory and methods*. Security and defence falls to 25 members, Foreign policy and diplomacy to 34, and War grows from 4 to 12.

**Rationale.** Splitting the two large themes into new ones was the alternative, and it was rejected because each move here had an existing theme that fitted better, so the taxonomy stays at seventeen themes. For Theory and methods, moving law and the disciplines out was considered, but no existing theme takes International relations or History, and a theme for them alone would have been a second catch-all. The rename changes the theme's URL slug, so a shared link filtering on `theory-and-methods` stops filtering. Peace, mediation and reconciliation falls from 10 members to 5 and is the theme to watch.

**Who decided.** Maintainer (AL), in [PR #1954](https://github.com/EISSeuropa/netsec.github.io/pull/1954).

**Revisit when.** Peace, mediation and reconciliation stays at 5 members or fewer through the next two releases, which would argue for merging it into War, or any theme passes 40% of the members with keywords again.

## 2026-09-26 · Open calls live in the news file as a `call` type

**Context.** The home page's new Now row needed a list of open calls with closing dates, for the grants and for the ESSC 2027 call for papers when it opens. A call already gets a news item when it is announced, so the question was whether to keep calls in a separate `data/calls.json` or mark the news item itself.

**Decision.** A call is a news item with `type: "call"`, and its closing date is the item's `homeUntil`, which also takes it off the home page after that day.

**Rationale.** One record per call means one place to edit and one translation to maintain, and the issue-driven publisher (`Type: Call`, `Closes: YYYY-MM-DD`) covers it without a second workflow. A separate file would have duplicated the title and link of an item that already exists. The cost is that a call with no news announcement cannot be listed, which has not happened so far.

**Who decided.** Maintainer (AL), in PR #1881.

**Revisit when.** Calls start needing fields a news item does not carry, such as eligibility or amounts per call, or the Open calls tile regularly lists more than two items.

## 2026-08-28 · Build generated files at deploy time rather than committing them

**Context.** 582 of 1,193 tracked files were written by a machine. Each one needed a CI gate proving it was current, and each of those gates could fail a pull request that had not touched it. A two-line styling change rewrote 315 pages, which made the record of what actually changed unreadable and meant two styling changes could never be in progress at once.

**Decision.** The 84 Open Graph cards, the 252 profile pages and the `?v=` cache-bust tokens are built by the Pages deploy and are no longer committed. Their drift gates are retired. The 213 member image variants stay committed.

**Rationale.** The measurement decided the scope. Across all history the profile pages were 19,358 blobs and 448 MB at 77 rewrites per file, the cards 256 blobs at 3 rewrites each, and the image variants 144 blobs and 1.9 MB at one write each. The first two were worth moving and the third was not, and moving it would have made Pillow a dependency of the publish path where a silent absence ships a directory with every headshot broken. The deploy asserts that the counts match `data/bios.json` before it will publish, since the profile pages name the card URL without testing the file.

**Who decided.** Maintainer (APB-LDN), on measurements taken in the session. Tracked as [#1716](https://github.com/EISSeuropa/netsec.github.io/issues/1716), superseding [#119](https://github.com/EISSeuropa/netsec.github.io/issues/119).

**Revisit when.** The deploy's render step becomes the constraint on publish time, currently 35 seconds of a 74-second build. Caching the card manifest between runs is the first thing to try.

## 2026-08-17 · Let a newer Pages deploy cancel the one holding the concurrency slot

**Context.** The deploy workflow ran under `concurrency: {group: pages, cancel-in-progress: false}`, chosen so a queued deploy would wait rather than truncate one already in flight. On 11 August 2026 a deploy job entered the `queued` state and was never handed a runner, so it neither progressed nor failed. It held the `pages` slot for six days. Every scheduled and push-triggered deploy afterwards waited behind it and was cancelled when the next one arrived, which meant the live site stayed on the 11 August commit while four commits accumulated on `main`, two of them new member bios. Nothing raised an alarm, because GitHub records the blocked runs as cancelled rather than failed, and a scan of failed runs shows a clean board.

**Decision.** `cancel-in-progress` is now `true`, so a newer deploy cancels whatever holds the slot and proceeds. Both jobs also carry a `timeout-minutes` ceiling.

**Rationale.** The two failure modes are not symmetric in cost. A truncated deploy is republished by the next push or by the six-hourly heartbeat, which caps how long the site can lag at six hours, whereas a stuck slot froze the site indefinitely with no signal. The timeouts were the obvious first answer but cover less than they appear to, because the clock starts only once a runner picks a job up, and this job never got that far.

**Who decided.** Maintainer (AL).

**Revisit when.** A deploy is observed being cancelled mid-publish often enough to leave the site visibly wrong between the truncation and the next heartbeat, or GitHub adds a queue-time limit that would break the deadlock on its own.

## 2026-06-17 · Glossary field guide held off the live site until it matures, via a `published` flag

**Context.** The Glossary's "Concepts in European security studies" field guide built its first four factual concepts (CSDP, PESCO and the EDF, transatlantic burden-sharing, emerging and disruptive technologies) and its `FAQPage` / `DefinedTerm` structured data in the v1.12.0 batch. With only four entries, and the contested concepts still awaiting Working Group sign-off, the maintainer judged it too thin to put in front of COST evaluators as a v1.12.0 feature.

**Decision.** Hold the field-guide section off the live Glossary for the v1.12.0 release behind a `"published": false` flag in `data/field-guide.json` (which `build-field-guide.py` reads to blank the rendered region), and ship it in v1.13.0 once the concept set has grown and cleared WG sign-off. The built code, the four concepts, and their hand translations stay in the repo, so republishing is a one-line flag flip.

**Rationale.** Three options were live. (a) Ship the four concepts now was rejected: a four-item guide reads as a stub to evaluators, and the contested concepts need WG sign-off before any go public. (b) Revert the field-guide code entirely was rejected: it discards a working build pipeline and finished FR/DE translations, and the change was entangled with the keyword work it shipped alongside. (c) Gate behind a flag was chosen: it preserves the work, makes the eventual republish a one-line change, and keeps the `DefinedTermSet` JSON-LD on the COST-admin glossary terms, which are ready. The call also re-scoped v1.13.0 (the "working directory" release) around the field guide, because that release's headline directory features (profile pages, STSM hosting, ORCID publications, the mentorship matching panel) had shipped early into the v1.12.0 batch.

**Who decided.** Maintainer, [#998](https://github.com/EISSeuropa/netsec.github.io/issues/998) / [PR #1016](https://github.com/EISSeuropa/netsec.github.io/pull/1016).

**Revisit when.** The concept set clears Working Group sign-off and reaches enough entries to read as a reference (target v1.13.0), or the same flag mechanism is wanted for a second deferrable section.

## 2026-06-17 · ESSC page becomes a frozen snapshot archive served by a year-aware renderer

**Context.** After the Stockholm conference closed, the ESSC 2026 page still rendered from the live Indico feed. Left that way, a finished programme would mutate as the 2027 edition entered the data, and the page kept showing a "refreshed overnight" liveness cue for an event that was over.

**Decision.** The ESSC 2026 page renders from a frozen snapshot, `data/essc-2026-programme.json`, copied at conference close, not from the live Indico feed. The shared programme renderer became year-aware so one script serves every edition, reading the conference year and data source from the page, and a hidden, noindex, unlinked `essc-2027.*` template is parked ready for next year.

**Rationale.** Keeping the page on live Indico was rejected because a past programme would change under visitors as 2027 data landed. Hand-freezing the HTML was rejected because it loses the renderer's member-linking and shared popover and drifts from the shared component. Freezing the data and making the renderer year-aware was chosen: the page stays fixed, a single renderer serves all editions, and standing up next year's page becomes a data-and-template swap rather than a rebuild.

**Who decided.** Maintainer, v1.12.0 batch.

**Revisit when.** The 2027 conference cycle opens (flip `essc-2027` live), or the per-edition snapshot pattern needs generalising into a multi-year conference archive.

## 2026-06-04 · Research regions are a separate filter axis with a controlled vocabulary, shipped dark

**Context.** The theme filter captures *what* a member studies, not *where*. A geographic axis was requested ([#555](https://github.com/EISSeuropa/netsec.github.io/issues/555)) so a visitor could narrow the directory to, say, people working on Russia. The question was whether to fold regions into the existing theme list or run them as their own facet.

**Decision.** Research regions are a second, independent filter facet on `/people.html`, AND-combined with themes (so "cyber and Russia" is one query). They draw on a controlled vocabulary of eight regions held in the `regions` section of `data/keyword-aliases.json`, sourced from a new optional Research-regions checkbox on the join form. The row ships hidden and surfaces only once at least one member opts in.

**Rationale.** Three choices were live. (a) A separate AND-combined axis (chosen) is the only one that lets a visitor express topic-and-place together; folding regions into the theme list would force a single OR-selection and lose that. (b) Free-text plus post-hoc clustering (how themes work) was rejected for regions because regions have a small natural closed set, so a checkbox prevents fragmentation at the source rather than cleaning it up afterwards. (c) A fine country-level or sub-regional taxonomy was rejected in favour of the EU Institute for Security Studies' lean eight-region grouping, which keeps each cluster meaningful while the membership is still small. Shipping dark mirrors the mentorship-facet precedent: the code lands ahead of the data with zero visible artefact, and the maintainer activates it by adding the form question. First real data (two opt-ins) landed the same week.

**Who decided.** Maintainer (APB), [#555](https://github.com/EISSeuropa/netsec.github.io/issues/555) / [PR #558](https://github.com/EISSeuropa/netsec.github.io/pull/558).

**Revisit when.** A region chip stays a single-member singleton well past a healthy opt-in rate (taxonomy too fine), or members ask for sub-regions or country-level granularity.

## 2026-06-04 · Directory filters by clustered research themes, not raw keywords; peer-aligned eight-theme taxonomy

**Context.** Members submit free-text research keywords. They fragment badly: at the point of review, 20 keyword mentions across the directory carried 19 distinct values, only one shared. A filter driven by raw keywords therefore groups almost nobody, which defeats the point of a filter.

**Decision.** The directory's research-interest filter operates on a small curated set of broad **themes** (the `themes` map in `data/keyword-aliases.json`), not on the raw keywords. Member cards keep their specific keyword pills; clicking a pill selects that keyword's theme; exact-keyword lookup stays in the search box. The taxonomy is eight themes aligned with how peer bodies (EUISS, IISS, SIPRI, ECFR and similar) carve the field.

**Rationale.** Three options were weighed. (a) Filter the raw keywords (rejected: fragments, as above). (b) Replace free text with a controlled-vocabulary picker in the form (deferred: it kills the long tail of specific keywords that make a card informative, and adds form-maintenance burden). (c) Keep free text but cluster it onto themes for the filter (chosen): it groups people who work in the same area while preserving each person's own words on their card. For the taxonomy itself, a peer-aligned eight beat a bespoke home-grown set because peer alignment travels as the membership grows, sidesteps bikeshedding, and reads as credible to the COST evaluators and journalists who visit. A one-line hint under the filter heading ([PR #563](https://github.com/EISSeuropa/netsec.github.io/pull/563)) tells visitors the chips group people by their individual keywords, so the broad theme chips do not read as a mismatch with the specific card pills.

**Who decided.** Maintainer (APB), [PR #552](https://github.com/EISSeuropa/netsec.github.io/pull/552) (first clustering cut) and [PR #556](https://github.com/EISSeuropa/netsec.github.io/pull/556) (peer-aligned revision).

**Revisit when.** One theme comes to dominate the distribution (too coarse), or the membership grows large enough that eight themes feel blunt and a second tier is warranted.

## 2026-05-31 · One anchored Working Groups page rendered from cost.eu, not four pages or a tabbed view

**Context.** The site surfaced MC statistics throughout but did nothing with Working-Group data beyond the per-bio WG pills. The four WGs had no home for their objectives, leadership, members, or activities. cost.eu is the authoritative source for WG membership and leadership but lags three to four days behind reality, so any solution had to avoid hand-maintained copies.

**Decision.** A single page, `/working-groups.html` (with FR and DE), with `#wg1`..`#wg4` anchored sections. Leadership and the full membership render at runtime from a new `data/wg.json` surface the weekly cost.eu sync writes. The Memorandum-of-Understanding titles are adopted across the whole site.

**Rationale.** Three layouts were live: (a) one page with anchored sections (chosen), (b) four separate pages, (c) a tabbed single page. (a) keeps the four groups comparable on one scroll, gives the global nav a single URL to point at, and matches the render-from-JSON pattern already used on the directory, the ESSC programme, and the home page. (b) fragments navigation and multiplies the pages to translate. (c) hides three groups behind a click and is worse for deep-linking and SEO. Sourcing from `data/wg.json` (written by the cost.eu sync alongside the existing bios and WG-map surfaces) makes the page zero-maintenance: one leadership or membership change on the COST directory propagates to the page, the home cards, the About leadership, and the directory filter with no hand-edit.

**Who decided.** Maintainer (APB), v1.10.0. [#378](https://github.com/EISSeuropa/netsec.github.io/issues/378).

**Revisit when.** A WG's membership grows large enough that the expandable card grid is unwieldy (this is the *sticky directory side panel* under-watch item), or the four groups diverge enough in purpose to warrant separate pages.

## 2026-05-31 · Roadmap marks the next release "In progress" presentationally, not in the static markup

**Context.** The next incoming release should read as active on the public roadmap rather than sitting as "Planned". But the static card class (`rm-entry planned`) is exactly what `promote-roadmap.py` looks for at release time to flip the card to "Shipped".

**Decision.** `assets/js/roadmap-progress.js` promotes the first still-planned version card to "In progress" at render. The static markup stays `class="rm-entry planned"`. The promotion is presentational only.

**Rationale.** Two options: (a) flip the static class to `in-progress` in the HTML, (b) flip it in JS at render (chosen). (a) would break the release tooling, which scans for the `planned` card to promote, and would need a manual edit every cycle. (b) is systematic: whichever card is next-up promotes itself, so a shipped release automatically hands the badge to the following one with no per-release edit, and the static class the tooling depends on never moves. It fails soft, a no-JS visitor sees "Planned".

**Who decided.** Maintainer (APB), v1.10.0.

**Revisit when.** The roadmap ever needs a genuinely persistent in-progress state (for example a release that stalls mid-cycle) that should survive in the static HTML and the GitHub Release snapshot.

## 2026-05-28 · Render home-page event and news cards from JSON at runtime, keep hand-coded HTML as fail-soft fallback

**Context.** The home-page event cards (and the parallel news cards) were hand-authored HTML across three locales, `index.html`, `index.fr.html`, `index.de.html`. The same events also lived structurally in `data/events.json` to power `/calendar.ics`. Two-place authorship had already produced visible drift (the home page once carried an "applications open" CTA for the Summer School after applications had actually closed; PR #248 papered it over by hand). v1.9.0 needed to close this drift class for both event and news cards.

**Decision.** Both event and news cards render at runtime via inline JS that reads `data/events.json` and `data/news.json`. The hand-coded HTML in each home page stays in place as a fail-soft fallback; the renderer empties the target container and rebuilds the cards on success. JSON schema carries `{en, fr, de}` blocks for every locale-specific field.

**Rationale.** Three options were live: (a) runtime render via inline JS (chosen); (b) build-time render via a Python script that writes the HTML in-place at sync time; (c) leave the cards hand-coded and add only the data layer. (b) wins on SEO and works without JS but is heavier, needs a CI hook on every `events.json` / `news.json` edit and a build artefact in the deploy pipeline. The site has no build step today by deliberate choice ([2026-05-22 entry](Decisions#2026-05-22--stay-on-plain-html-defer-eleventy-adoption), *Stay on plain HTML; defer Eleventy adoption*); introducing one for two card lists isn't the right trigger. (a) mirrors the established pattern on `people.html` (directory), `essc-2026.html` (programme), `about.html` (founding cohort) so the codebase remains uniform. (c) was rejected: it left the data layer existing without consuming it, which is the worst of both worlds. The fail-soft fallback means a `data/events.json` parse error or fetch failure still leaves visitors with a coherent page rather than an empty section.

**Who decided.** Maintainer (APB), v1.9.0 Phase 0 scope discussion. [#249](https://github.com/EISSeuropa/netsec.github.io/issues/249).

**Revisit when.** The first time a non-JS visitor reports a missing card section. Or if we adopt a build step for unrelated reasons (Eleventy, Hugo, etc.), at that point (b) becomes cheap.

## 2026-05-28 · Per-card *Add to calendar* dropdown reparents to `<body>` to escape `.glass` stacking context

**Context.** v1.9.0 Phase 2 added an *Add to calendar* dropdown on each home-page event card (Google / Outlook / Apple webcal / direct `.ics`). First implementation absolutely-positioned the menu inside the card with `z-index: 20`. The menu rendered fine but was visually occluded by the next card down (only the first menu item, "Google Calendar", was visible, the rest hidden).

**Decision.** On first open, the renderer reparents the menu element to `<body>` and pins it with `position: fixed` against the trigger's `getBoundingClientRect()`. Page scroll / window resize close the menu rather than tracking the trigger.

**Rationale.** Root cause was a CSS stacking-context trap: `.event-card` carries `.glass` → `backdrop-filter`, which per W3C spec creates a new stacking context. A `z-index: 20` absolute child stays inside that context, and the NEXT card's own backdrop-filter context can render above it. Four fixes considered: (a) bump z-index higher (doesn't escape the parent context); (b) drop `backdrop-filter` from `.glass` (defeats the visual design); (c) native Popover API with anchor positioning (Chrome 125+ only, Firefox / Safari still partial); (d) body-portal with JS-computed coords (chosen). (d) escapes every parent stacking context cleanly, works in all browsers, and mirrors the pattern already in the codebase for the ESSC member-preview popover ([2026-05-23 entry](Decisions#2026-05-23--prefix-all-new-css-class-families-to-avoid-shadowing-existing-ones) era). The scroll-close-rather-than-track choice avoids reflow churn and matches every other popover dismissal on the site.

**Who decided.** Maintainer (APB), surfaced via screenshot review of the v1.9.0 Phase 3 PR (#261); fix landed in PR #262.

**Revisit when.** If CSS Anchor Positioning ships in Firefox + Safari at stable and we hit two or more popovers that would benefit from a uniform pattern, revisit a migration to the native Popover API + `position-anchor`.

## 2026-05-25 · Indico Bearer-token writes unlocked by the admin flag on the bot user, not by token scope

**Context.** `INDICO_WRITE_TOKEN` is a Personal Access Token issued under a bot account on `indico.eiss-europa.com`. The read side (`scripts/sync-indico.py`) has been working against `/export/*` for months; the write side (`scripts/indico_patch.py`, for fix-plans like session renames or affiliation corrections) was newly being added in PR #211 of the v1.8.0 cycle. Every probe against `/event/<id>/manage/*` returned `HTTP 403`, with `Vary: Cookie`, a fresh `Set-Cookie` header, and no `WWW-Authenticate`. The pattern matched what an anonymous session looks like, which read as "Bearer auth is being ignored on these routes".

Four probe rounds walked the permission ladder. Read-only scope on the bot's PAT: 403. Scope upgraded to `full:everything` plus every other available box ticked (`Classic API (read only)` + `(write only)`, `Event registrants`, `Everything (all methods)` + `(only GET)`, `User information (read only)`): identical 403. We then tried admin promotion on the bot user account itself, separate from the token.

**Decision.** Set the **admin** flag on the bot user account on Indico. That single change flipped all `/event/<id>/manage/*` endpoints to `200 OK` (session-modify returns the wtforms `{html, js}` payload, contribution REST OPTIONS reports `PATCH, DELETE`, the `/edit` wtforms endpoints accept `POST`). The token scope and shape did not change. The "anonymous-session 403 with `Vary: Cookie`" pattern was Indico's standard auth-then-permission flow, falling through to the public render path when the authenticated user lacked management permission. Documented as the operational precondition in `docs/indico-patch.md`; every Indico write tool (the existing read-only `sync-indico.py` stays as-is, the new `indico_patch.py`, the new `indico_clean_duplicate.py`) inherits this requirement.

**Rationale.** The two credible alternatives were OAuth and a scope expansion. OAuth would have meant a per-event admin or category-manager role on the bot, which is closer to the principle of least privilege than the global admin flag. We rejected it because (a) the COST event series we manage is wholly under our control, so the global flag does not actually expand the bot's reach beyond what we already have, and (b) OAuth would have required an external authorization endpoint and a token-refresh dance that the script-driven workflow does not naturally fit. Scope expansion does not unlock these routes at all, which is the finding the four probe rounds nailed down. The admin flag is the simplest credential shape that works, and the bot's blast radius is limited by the fact that `INDICO_WRITE_TOKEN` lives only as a GitHub Actions secret and is never available locally.

**Who decided.** Maintainer (Dr Arthur Laudrain), 25 May 2026.

**Revisit when.** Indico either (a) ships per-route token scopes that map to the management API surface, at which point we drop the bot's admin flag and switch to a scoped token, or (b) deprecates the cookie-session fallback on `/manage/*` and returns a proper `401 + WWW-Authenticate` for unauthenticated requests, at which point the next round of probing becomes a five-minute exercise instead of four PRs. Tracking issue [#210](https://github.com/EISSeuropa/netsec.github.io/issues/210) carried the investigation; closed once `indico_patch.py` was un-parked.

## 2026-05-25 · Dual-`<img>` dark-mode logo over `<picture media="prefers-color-scheme: dark">`

**Context.** The v1.8.0 brand deployment shipped two header logo lockups, a light variant on coloured + white backgrounds (`netsec-lockup-primary.png`) and a white variant on dark backgrounds (`netsec-lockup-white.png`). The obvious shape for swapping between them is a single `<picture>` element with a `<source media="(prefers-color-scheme: dark)">` and a default `<img>`: idiomatic, well-supported, and zero JavaScript. The site's theme toggle, however, is JS-controlled. A floating button writes `.dark` to `<html>` on click and persists the choice in `localStorage`; the OS `prefers-color-scheme` only matters as the initial default before the user overrides it.

If we used `<picture media="prefers-color-scheme: dark">`, the logo would track the OS while every other surface tracks the `.dark` class. A visitor on a light OS who flipped the page to dark would see the dark page chrome with the light-background logo embedded in it.

**Decision.** Ship two `<img>` elements in parallel, both in the DOM at all times, with CSS toggling visibility off the `.dark` class. Default state hides the dark variant; `html.dark` reveals it and hides the light variant; the existing `.dark` selectors already cover the rest of the page styling, so the logo just rides along. On viewports below 700 px, both lockups hide and a third `<img>` (`netsec-mark.png`, 32×32 mark only) replaces them so the header has room for the hamburger, language switcher, and theme toggle.

**Rationale.** The cost is a small bandwidth overhead: the browser downloads both light and dark lockup PNGs even though only one renders. At 14 kB and 12 kB respectively the overhead is sub-perceptible on any modern connection, and both files are HTTP-cached after first load so it's a one-time hit per visit. CSS `filter: invert()` was also considered as a single-asset alternative but rejected outright because it destroys the petal gradient that is the brand's defining element. A single `<picture>` with a JS-coordinated `<source>` swap was considered too: workable but adds runtime complexity (the theme-toggle now needs to know about the logo's source set), where the dual-`<img>` form keeps the swap declarative in CSS.

**Who decided.** Maintainer (Dr Arthur Laudrain), 25 May 2026.

**Revisit when.** The site adopts a different theming primitive than the `.dark` class (e.g. a CSS variable cascade keyed off `prefers-color-scheme` directly, with the toggle writing a custom property override), at which point the `<picture>` form lines up naturally and the dual-`<img>` becomes redundant. Or when the bandwidth cost matters because the lockup PNGs grow significantly heavier than the current 12-14 kB pair.

## 2026-05-25 · Duplicate Indico's ESSC 2026 event for ESSC 2027 and selectively clean inherited content

**Context.** Each year's European Security Studies Conference runs as its own Indico event. ESSC 2026 (event 22 on `indico.eiss-europa.com`) was itself created by duplicating ESSC 2025, which carried over a useful config payload (abstract submission types, review workflow, custom fields, role assignments, registration form, theme, important dates) but also carried the previous year's contributions and sessions. The friendly-ID counter on contributions did not reset, so ESSC 2026's first new abstract landed as #198 rather than #1.

Looking ahead to ESSC 2027, the same question came up: duplicate from ESSC 2026, or create cleanly from scratch and reconfigure?

**Decision.** Duplicate ESSC 2026 to create ESSC 2027, then immediately run `scripts/indico_clean_duplicate.py` to remove inherited contributions and sessions while leaving configuration intact. The cleanup script lists inherited content via the read API and selectively `DELETE`s it via the management API; a hardcoded `PROTECTED_EVENTS` allow-list refuses to touch ESSC 2026 unless `--force` is passed; dry-run is the default and explicit `--delete <category>` is required per content type, with no "delete everything" shortcut.

**Rationale.** Reconfiguring an Indico event from scratch is hours of clicking through forms (the abstract submission types alone are seven distinct forms with named-field sets that took us a week to settle on for ESSC 2025); we picked duplicate-and-clean to preserve that investment. The cost is the friendly-ID counter problem, which we resolve mechanically with the cleanup script rather than ask submitters to live with #342 as their first abstract. Whether deleting records actually resets the counter is the open question for the first real apply against ESSC 2027 (Indico's `friendlyId` allocation on a thinned event is undocumented and the probe rounds did not get to confirm it end-to-end). If the counter does not reset, the fallback is to create ESSC 2027 fresh and accept the configuration re-entry cost; the cleanup tool still has standalone value for mid-year cleanup of accidentally-copied content.

**Who decided.** Maintainer (Dr Arthur Laudrain), 25 May 2026.

**Revisit when.** The first ESSC 2027 prep apply confirms or refutes whether deletion resets `friendlyId`. If it refutes, this entry gets a follow-up reversing the recommendation to "create fresh, accept the reconfiguration cost" and the cleanup tool becomes a general-purpose tidy rather than the ESSC-N to ESSC-N+1 mechanism. Tracking issue [#210](https://github.com/EISSeuropa/netsec.github.io/issues/210) carried the design conversation; one open ID-namespace subtlety on contribution REST `PATCH` is still pending live validation.

## 2026-05-24 · Daily Indico sync opens a pull request instead of pushing to main

**Context.** `scripts/sync-indico.py` runs nightly at 03:45 UTC via `.github/workflows/sync-indico.yml`, refreshing `data/indico.json` with the latest ESSC programme. The original workflow committed the change directly to `main`. After the v1.6.0 launch the `protect-main` ruleset tightened to require all changes through a pull request with four passing checks; the next nightly sync hit `GH013: Repository rule violations found` and refused to push.

**Decision.** Replace the direct push with `peter-evans/create-pull-request@v7`. The workflow opens (or updates) a PR on a stable branch `indico-sync/auto`, labels it `automated`, and enables auto-merge with squash. CodeQL still runs on the bot PR (a separate workflow that triggers on `pull_request` events), all four required checks complete, auto-merge fires, and the daily cadence stays hands-free.

**Rationale.** The alternative (carve out a ruleset bypass for the workflow identity, or run the script under a personal access token with admin bypass) was rejected: the bypass would weaken the same guarantee the ruleset exists to provide. The PR-based flow puts the bot through the same gates as a human, which is the right default for a workflow that writes to a public-facing data file. Tested with a manual `workflow_dispatch`, PR opened, checks passed, auto-merged at 12:14 UTC the same day.

**Who decided.** Maintainer (Dr Arthur Laudrain), 24 May 2026, in the v1.6.1 release window.

**Revisit when.** The bot starts producing PRs too noisy to auto-merge (eg. recurring spurious changes that aren't no-ops), or `GITHUB_TOKEN`-opened PRs stop triggering the CodeQL workflow. Tracking issue [#161](https://github.com/EISSeuropa/netsec.github.io/issues/161) closed once the path was validated.

## 2026-05-24 · Link events.json to Indico via `indicoEventId` instead of deriving it

**Context.** ESSC dates and title were duplicated across two data files: `data/indico.json` (refreshed daily from Indico) and `data/events.json` (hand-curated, drives `calendar.ics` and the home-page "upcoming event" banner). A maintainer who fixed a typo on Indico had no mechanical reminder to fix `events.json`. The live programme and the .ics feed could silently disagree.

**Decision.** Add an opt-in `indicoEventId` field to entries in `data/events.json`. On every sync, `_patch_events_json()` walks events.json, looks up each linked entry in the fresh Indico payload, and overwrites a tight allow-list of fields (`summary`, `start`, `end`). Hand-curated fields (`description`, `location`, `url`, `categories`) stay untouched. After patching, `_regenerate_calendar()` rebuilds `calendar.ics` so the drift CI check stays green.

**Rationale.** Three options were on the table: (A) a CI drift check that fails the PR but doesn't fix anything, (B) the link-field auto-patch above, (C) a refactor that drops `events.json` entirely and derives Indico-tracked entries from `indico.json` with a separate `events-supplemental.json` for non-Indico items. Option B was picked because it solves the immediate drift problem in ~50 lines without touching any consumer (calendar generator, banner JS, news cards), and because `location` is hand-curated with a richer postal address than Indico exposes (`Stockholm University, Frescativägen, 114 19 Stockholm` vs. `Stockholm University`). Option C is the right long-term shape and is tracked in [#170](https://github.com/EISSeuropa/netsec.github.io/issues/170); it will get picked up when a second Indico-tracked event lands in `events.json` and the duplication is felt twice.

**Who decided.** Maintainer (Dr Arthur Laudrain), 24 May 2026.

**Revisit when.** A second Indico-tracked event joins `events.json` (the duplication is felt twice and the refactor pays off), Indico starts exposing the fuller copy we hand-curate today (the overlay layer collapses), or we do a broader rebuild of the home-page events surface for v1.8.0 Phase 2 IA work.

## 2026-05-24 · Update `[Unreleased]` in CHANGELOG per PR, not at release time

**Context.** When v1.6.1 was being prepared, the `[Unreleased]` block in `CHANGELOG.md` was empty even though eleven user-visible PRs had merged since v1.6.0. Reconstructing the batch from `git log` plus PR titles is a 30-minute exercise; details (which files, which user-facing surfaces, which follow-up issues) are easy to miss when read back cold. The pattern was set to repeat for every release.

**Decision.** Every PR that ships a user-visible change adds at least one bullet under `[Unreleased]` → `#### Added` / `#### Changed` / `#### Fixed` in the same PR. Exempt: dependabot / Renovate PRs, the automated `indico-sync/auto` data refresh, and any internal-only commit (docs refresh, CI tooling, working-tree hygiene). Captured as a sub-rule under §4 in `CLAUDE.md` so the next maintainer inherits the habit. Cutting a release reduces to: read `[Unreleased]`, decide on the title, `scripts/release.sh`.

**Rationale.** The alternative is the status quo, let `[Unreleased]` accrue empty, write it at release time. The cost of in-PR maintenance is one bullet per PR (call it 30 seconds). The cost of reconstruction is on the order of half an hour per release. Over 10 releases per year, the in-PR pattern saves about 4 hours and avoids the omissions that come with cold reading.

**Who decided.** Maintainer (Dr Arthur Laudrain), 24 May 2026.

**Revisit when.** The rule produces friction visible enough to slow PR throughput, or a release where the bullets-as-they-land approach produces an `[Unreleased]` so chaotic that a release-time rewrite happens anyway.

## 2026-05-23 · Prefix all new CSS class families to avoid shadowing existing ones

**Context.** While building the speaker-preview popover on the ESSC programme page (v1.6.0), the new container element was given the class `.member-card`. That was already the directory's main card class on `/people.html`, in continuous use since launch. The new popover rules (`position: fixed`, `width: 360px`, `box-shadow`, `overflow: hidden`) cascaded onto every directory card, stacked them all at the viewport's top-left, and broke the directory. The regression made it through code review because both rule blocks lived ~1500 lines apart in `assets/css/site.css` and neither author of either block looked at the other.

A site-wide stylesheet without component-level scoping (no CSS Modules, no `<style scoped>`, no PostCSS namespace plugin) means every new class lives in the same namespace as every existing one. The lesson cost a deploy.

**Decision.** Two-part guard.

1. **Naming convention.** Every new component class family in `assets/css/site.css` gets a short feature prefix that scopes it visually and lexically. The popover container is `.essc-member-card`, its children are `.essc-member-card-*`. The ESSC programme grid is `.programme-*`. The roadmap timeline is `.rm-*`. The pattern matches what's already in place for `.rm-*` and `.programme-*`; the new rule is that *any* feature that owns more than one selector follows it. One-off utility classes (`.glass`, `.eyebrow`, `.lede`) stay flat, they're cross-cutting by design.

2. **CI lint.** `scripts/check-css-class-collisions.py` runs on every PR that touches the stylesheet (`.github/workflows/css-class-collisions.yml`). It flags two patterns: a class declared as the sole-compound selector of two rule blocks more than 200 lines apart (heuristic for "different feature area"), and a BEM child `.foo-bar` declared >200 lines from the nearest `.foo`. The threshold catches the kind of mistake that caused the directory regression while letting legitimate theme variants (`.dark .foo` near `.foo`, `@media print` overrides, multi-class focus-visible groups) through. A `/* css-collision-allow: .my-class */` inline marker handles known-safe cross-cutting cases.

**Rationale.** The naming convention is the lightweight half, costs nothing per PR, eliminates the class of bug by construction. The lint is the safety net for when the convention is forgotten. Together they replace the manual "did I check for collisions?" step with a mechanical one.

The alternative (introduce a templating layer that supports scoped styles, e.g. Eleventy + PostCSS) was considered against the 22 May *Stay on plain HTML* decision and rejected for the same reasons listed there. A linter is cheaper than a build-stack migration.

**Who decided.** Maintainer (Dr Arthur Laudrain), 23 May 2026, on the back of the v1.6.0 release.

**Revisit when.** The lint produces a false-positive rate that exceeds maintainer patience (currently zero on `main`; two known-safe entries flagged and suppressed via inline marker). Or when the stylesheet grows past ~4000 lines and the 200-line threshold becomes noisy, at which point either the threshold gets re-tuned or the CSS gets split into per-feature files.

## 2026-05-22 · Stay on plain HTML; defer Eleventy adoption

**Context.** The Indico-sync question (a programme grid on the ESSC 26 page, sourced from `indico.eiss-europa.com`) raised a structural fork: keep NetSec on plain HTML + Python generators, or adopt Eleventy/Nunjucks to mirror EISS more directly? The EISS design doc at [`EISSeuropa/EISSeuropa.github.io/docs/indico-programme-integration.md`](https://github.com/EISSeuropa/EISSeuropa.github.io/blob/master/docs/indico-programme-integration.md) is written to be transferable to NetSec, but the cleanest transfer assumes an Eleventy-shaped target.

We compared the two stacks honestly. Plain HTML scales linearly per chrome change (e.g. PR #111 touched 35 files to correct the FR/DE beta-ribbon copy); Eleventy collapses those edits to a single include. Against that, Eleventy adds a Node toolchain, a build step before preview, a templating learning curve, and a layer between source and what's served. The drift checker (`scripts/check-i18n-drift.py`) has been carrying NetSec just fine, the cost of duplication is real but manageable, and the visual quality of the current site (gradient hero, glass UI, expand-in-place directory, search overlay) was built *on top of* the plain-HTML stack, not constrained by it. Output quality is a function of CSS + interaction design, not the templating engine.

**Decision.** Stay on plain HTML + Python build-time generators (`scripts/inject-seo.py`, `scripts/build-search.sh`, `scripts/build-bio-search-stubs.py`) for now. The Indico-sync work proceeds without an Eleventy refactor, same shape as the existing generators: a Python script writes `data/indico.json`; rendering happens build-time via a separate generator or, for prototyping, at runtime via inline JS (the pattern already used for `data/bios.json`).

**Rationale.** A switch to Eleventy is a large refactor (45 HTML files reshaped + a new Node dependency) for a single feature. Output quality wouldn't improve. The drift problem is real but tractable today. Three or four templating-heavy features in flight at once would shift the calculus, one Indico-sync doesn't.

**Who decided.** Maintainer (Dr Arthur Laudrain), 22 May 2026.

**Revisit when.** Any of:
- Three or more templating-heavy features queued at once (e.g. publications listing + news feed + MC-plenary archive + programme grid).
- Chrome-edit cadence exceeds one large multi-file PR per month for two consecutive months, the per-PR file-touch overhead becomes meaningful.
- We're about to add a new locale (would be 60 files instead of 45).
- The drift checker starts surfacing recurring misses that the team finds hard to keep up with.

Until any of those trigger, the Eleventy question stays off the table. The EISS design doc remains the canonical reference if the question is reopened.

## 2026-05-21 · Migrate FAQ and Glossary to the public site

**Context.** The FAQ and Glossary were the two Wiki pages most
likely to be wanted by people who never come to GitHub:
prospective members, journalists asking what NetSec *is*, and
academics encountering COST jargon for the first time. The Wiki is
a fine working surface for members but a poor discoverability
surface for everyone else. The maintainer also flagged a growing
risk that the FAQ would drift between two surfaces (Wiki + site)
if we tried to keep both authoritative.

We considered four options:

1. **Status quo.** FAQ + Glossary stay on the Wiki only.
2. **Auto-mirror.** A GitHub Action renders the Wiki Markdown into
   site HTML on every push.
3. **Selective migration.** Move FAQ + Glossary to the public site
   as the source of truth; everything else (meetings, decisions,
   how-tos, WG pages, templates, lessons learned) stays on the
   Wiki.
4. **Full migration.** Bring the entire Wiki onto the public site.

**Decision.** Option 3, selective migration. Ship FAQ at
`/faq.html` and Glossary at `/glossary.html` (EN / FR-beta /
DE-beta). Wiki `FAQ.md` and `Glossary.md` become stubs pointing at
the public URLs. Everything else stays on the Wiki.

**Rationale.** Option 1 fails the discoverability criterion the
maintainer raised explicitly. Option 2 multiplies the build
surface, Markdown-to-HTML rendering with our existing
glassmorphic design system means either ugly auto-output or a
custom template; either way, debugging diverging surfaces would
eat days. Option 4 conflates a *working space* with a *public
brochure*: meeting notes, lessons learned, and the decisions log
benefit from the Wiki's no-PR, edit-in-the-browser model, and they
do not need to be SEO-indexed for the wider world. Option 3 picks
the two pages where the audience tilts public, while keeping the
members' working space intact.

**Discovery surface.** To compensate for the FAQ and Glossary not
being in the top nav (the nav is full at ten items), the home page
gains:

- a four-card *Find out more* grid at the end of the About section
  (FAQ, Glossary, Press kit, members' Wiki);
- a tinted *For NetSec members* strip between Outputs and Contact,
  with two CTAs (*Open the Wiki* / *e-COST portal*), MC reps and
  WG participants do not drift to GitHub on their own and need
  signposting;
- footer links to FAQ and Glossary on every page, slotted between
  Licensing and Press kit.

**Implementation notes.**

- New files: `faq.html` + FR/DE, `glossary.html` + FR/DE.
- `data/i18n-state.json` gains entries for both pages × FR / DE.
- `scripts/inject-seo.py` PAGES list extended with `faq` and
  `glossary`; canonical, OG, Twitter Card, JSON-LD WebPage applied.
- `sitemap.xml` adds the two new URLs with `hreflang` siblings;
  `/sitemap.html` (and FR / DE) lists them in the *About &
  policies* branch (plus *Press kit*, which had been missing).
- Wiki `FAQ.md` and `Glossary.md` rewritten as short stubs that
  link to the public URLs and explain how to suggest a new entry
  (contact form or PR against the HTML).

**Revisit when.** Any of: (a) the public FAQ exceeds ~30 Q&As and
the single-page layout starts to bog down; (b) we add a fifth
similar reference page and the *Find out more* grid grows past
four cards; (c) a new nav slot opens up and we want to promote
*About > FAQ* into a proper top-level dropdown.

**Who decided.** Action Chair / site maintainer (proposed AL,
agreed by Action Chair).

## 2026-05-21 · Click-to-expand on compact directory cards

**Context.** The directory at `/people/` now offers a *compact*
view (denser grid, no bio, no contact icons). Compact cards
visually invite a click but were doing nothing on click. We had
six options for the affordance:

1. Expand in place, clicked card grows to detailed form, siblings stay compact.
2. Modal / sheet overlay, full card in a centred dialog.
3. Sticky side panel (desktop) / bottom sheet (mobile).
4. Deep-link to detailed mode for the whole grid.
5. Hover preview on desktop, tap-action on mobile.
6. Do nothing, compact is scanning-only.

**Decision.** Ship **Option 1** now, **Option 3** later. The
expand-in-place approach is the lowest-friction interaction we can
ship today, no modal layer, no focus trap, no scroll lock, and
covers the immediate need at a fraction of the engineering of a
sticky panel.

**Rationale.** Today, member count is in double digits; the
"sticky panel" pattern shines when members actively browse the
directory as a tool ("find someone from Greece who works on WG3"
and skim a dozen profiles). At our current scale the in-place
flip is plenty. The deferred upgrade is tracked at
[Issue #72](https://github.com/EISSeuropa/netsec.github.io/issues/72)
with explicit triggers to do the work (membership past ~150,
layout-disruption complaints, free week).

**Implementation notes.**

- One CSS class (`.is-expanded` on a `.member-card`) reverts that
  card's compact-mode overrides, leaving the rest of the grid
  compact.
- Click on the card body toggles expansion. Click on contact
  icons (links / buttons) inside the card behaves as before.
- Keyboard: cards become focusable in compact mode (`tabindex=0`),
  Enter / Space expands, Esc collapses, and click-outside
  collapses.
- URL hash `#slug` mirrors the expanded card so the state is
  shareable; deep-links to a member's slug auto-expand on load.
- A new `+` button in the directory toolbar (next to the `?`
  tour-trigger) smooth-scrolls to the join card and focuses the
  CTA, the quickest path to "add my bio".

**Revisit when.** Any one of the triggers in Issue #72 fires.

**Who decided.** Site maintainer (AL).

## 2026-05-20 · Branch & tag protection via GitHub rulesets

**Context.** The repo had grown to the point where a single
catastrophic operation, force-pushing `main`, deleting `main`,
re-pointing a published release tag, could quietly undo Deliverable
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

**Rationale.** Routine flow is unaffected, PR, CodeQL, squash-merge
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

- **MAJOR** (`x.0.0`), foundational reset of scope, identity, or
  platform. Rare.
- **MINOR** (`1.x.0`), a big new project: a new top-level page,
  a new pipeline, a new locale, a new top-level feature. Default
  for substantive work.
- **PATCH** (`1.0.x`), bug fixes, copy edits, content refreshes,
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

- `netsec-cost.eu`, the world, polished and multilingual.
- `docs/`, site maintainers and admins, technical reference.
- This Wiki, NetSec members and MC reps, working knowledge.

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

*Last reviewed: 2026-06-03 by AL*
