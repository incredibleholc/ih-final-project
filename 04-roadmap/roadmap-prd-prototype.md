# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scope:** StreamLine Spotlight · Scenario A backlog (A1–A10) · 6 engineers · 2-month cycle. **Persona:** Engaged Casual Browsers. **Primary metric:** content searched then played (target +45%). **Guardrail:** daily active users.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1 | Spotlight Curated Rail: hand-picked homepage rail that bypasses the algorithm | 5 | 2 | Quick Win | 70 Core | Now | Directly answers the algorithmic-rows pain in the M2 moment of misery; cheapest route to more search-then-play |
| A4 | Mood-Based Entry Point: pick a mood on login to filter the rail | 5 | 3 | Major Project | 70 Core | Now (v1), Next (full) | Narrows the 20–30 minute search to a mood, the decision the M2 persona gets stuck on |
| A7 | Curator Profiles: follow editorial curators' taste | 4 | 3 | Major Project | 20 Adjacent | Next | Extends curation to a new surface; the M2 interview shows curator trust is what engaged users want |
| A2 | "Why You'll Love This" label: AI reason a title matches taste | 3 | 2 | Fill-In | 70 Core | Later | Reduces decision paralysis, but AI reasons cut against the human-curation trust in the AI synthesis; hold until A1 shows whether curation alone moves the metric |
| A3 | Hidden Gem Badge on high-quality, low-viewcount titles | 3 | 1 | Fill-In | 70 Core | Later | Cheap, but a badge doesn't change the Friday-night decision on its own |
| A6 | Spotlight Digest Email: weekly email with 3 personalised picks | 3 | 2 | Fill-In | 20 Adjacent | Later | Targets the retention data, but it's a new channel and a distraction this cycle |
| A5 | Personalized Spotlight Queue: AI "Your Spotlight" list per taste profile | 3 | 5 | Time Sinker | 10 Explore | Cut | Repeats the algorithmic lists users distrust, at the highest effort in the backlog |
| A9 | Advanced Filter Engine: filter by decade, language, runtime | 3 | 3 | Time Sinker | 70 Core | Cut | Engineering-origin; filters don't solve the curation gap, and search already exists |
| A8 | Watch Party (Spotlight): synchronised group viewing with chat | 1 | 5 | Time Sinker | 20 Adjacent | Cut | Sales-origin; no link to the churn or discovery problem |
| A10 | Offline Download: download Spotlight titles for offline viewing | 1 | 4 | Time Sinker | 20 Adjacent | Cut | Sales-origin; doesn't address finding a film to watch |

### Now

Capacity: 6 engineers over 2 months. One major project (v1 slice) plus one quick win. No Explore item scores Value 4 or 5, so the second slot stays with the quick win.

- **A1 Spotlight Curated Rail (Core, quick win).** Ships a hand-picked homepage rail that bypasses the algorithm, for the casual-browser segment. **Done when:** the rail is live by week 4 and content searched then played is tracked against it.
- **A4 Mood-Based Entry Point v1 (Core, major project v1).** Ships a mood picker on login with 4 moods that filter the rail. **Done when:** the picker is live by week 8, mood selection is tracked, and DAU is checked against the guardrail.

### Next

- **A4 Mood-Based Entry Point, full rollout:** all moods, all markets, with mood filtering extended to search. Starts once v1 shows the primary metric moving.
- **A7 Curator Profiles:** scope is following up to 10 editorial curators, with their picks shown on the rail.

### Later

- **A2 "Why You'll Love This" label.** Outcome: lower decision paralysis on title pages. Source: M2 UXR (decision paralysis).
- **A3 Hidden Gem Badge.** Outcome: more discovery of under-watched titles. Source: M3 data (low-viewcount, high-quality titles).
- **A6 Spotlight Digest Email.** Outcome: recovered lapsed subscribers. Source: M3 retention.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A5 | Personalized Spotlight Queue | Repeats the algorithmic lists users distrust, at the highest effort in the backlog. |
| A8 | Watch Party (Spotlight) | Sales-origin, with no link to the churn or discovery problem this cycle. |
| A9 | Advanced Filter Engine | Engineering-origin. Filters don't solve the curation gap this cycle. |
| A10 | Offline Download | Sales-origin. It doesn't help a viewer find something to watch. |

### Now lane mix (70 / 20 / 10)

Now lane, actual: **100 / 0 / 0** (both items are Core). The 70/20/10 target isn't met within this lane: the Now slot is capped at one major project plus one quick win, and no Adjacent or Explore item qualifies for it.

Full backlog (10 rows), for reference: **50 / 40 / 10** (5 Core, 4 Adjacent, 1 Explore).

## PRD snippets

**Mood-Based Entry Point v1 (A4)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The Big Picture

**Vision:** Casual Browsers pick a mood the moment they open StreamLine, and get a short, curator-picked list that fits it, so the Friday-night search ends in a play, not a scroll.

**Press release.** Casual Browsers spend 20 to 30 minutes on a Friday night scrolling near-identical algorithmic rows, then give up, rewatch something familiar, or leave for Letterboxd, Reddit and JustWatch. Mood-Based Entry Point asks one question first: what do you feel like tonight? Four moods (Easy watch, Slow burn, Thrill me, Something new) filter the Spotlight rail to the curator picks tagged for that mood. Tapping a mood takes one tap, and the user can change it from a chip on home at any time.

The mood step replaces the decision the persona is stuck on. Instead of judging 200 thumbnails, they choose a feeling and see a short list that matches it, in the curators' order and with their names attached. That gives the persona a fast path to play, and the mood choice is the signal we need to see whether the search-then-play rate moves.

**Success metrics**
- **Primary:** content searched then played, from 34% today to 45% (+11 points) within the 2-month decision window.
- **Guardrail:** daily active users must not drop from current baseline.

### 2. The Details

**User stories**

1. **As a** Casual Browser opening StreamLine on a Friday night, **I want** to pick how I feel **so that** I get a short list that fits tonight without scrolling.
   - *Acceptance:* On first open of a session, the mood picker shows four moods before home. Tapping one opens home with the rail filtered to that mood in one tap.
2. **As a** Casual Browser whose mood has changed, **I want** to switch moods without starting over **so that** I can try another list in one tap.
   - *Acceptance:* A mood chip on home shows the current mood. Tapping it opens the four moods. Switching mood re-filters the rail immediately, with no reload.
3. **As a** Casual Browser who picked a mood with nothing in it, **I want** a clear next step **so that** I don't hit a dead end.
   - *Acceptance:* If the mood has zero titles in the user's region, the rail shows "Nothing for this mood yet" with the other three moods as buttons. The rail is never blank.

**Screens to build (exactly 3)**

1. **Entry point: Mood picker.** Heading ("What do you feel like tonight?"); four mood cards (Easy watch, Slow burn, Thrill me, Something new), each with a one-line description; no login field; a "Show all picks" link that goes to the unfiltered rail.
2. **Feature core: Mood-filtered rail and title page.** Mood chip (current mood, tap to change); the filtered rail of up to 10 tiles (title, year, runtime, curator name); tapping a tile opens the title page with the curator note and a Play button above the fold; the empty-mood message with the other three moods when needed.
3. **Success / confirmation: Playback started.** A confirmation strip showing the title, the curator, and the mood it came from ("Playing · Burning · Picked by Ana Reyes · Slow burn"); a Back to picks link that returns to the same mood.

**Functional requirements** (draft Must have, pending approval)
1. The mood picker appears on first open of each session for the Casual Browser segment, before the home screen renders, and shows exactly four moods.
2. Choosing a mood filters the Spotlight rail to curator-tagged titles for that mood only, in the order the curator set. No algorithmic ordering is applied.
3. The current mood is shown as a chip on home, and one tap opens the mood picker to change it. A change re-filters the rail with no reload.
4. The rail shows at most 10 tiles per mood. A title appears under a mood only if the curator tagged it with that mood.
5. The mood picker does not require login. It is available on every app open, signed in or not.
6. When a mood has zero valid titles in the user's region, the rail shows the empty-mood message and the other three moods. It never shows a blank rail.
7. The mood-selection event is logged with segment and mood ID. Impression, tile tap and play start events for the rail carry the same mood ID.

**Smart behaviors**

| Situation | Outcome |
|---|---|
| IF a Casual Browser opens the app, THEN | the mood picker shows before home, with four moods. |
| IF the user taps a mood, THEN | home opens with the rail filtered to that mood, in curator order. |
| IF the user taps the mood chip, THEN | the mood picker opens, and choosing a new mood re-filters the rail at once. |
| IF a mood has 0 valid titles in the region, THEN | the rail shows "Nothing for this mood yet" and the other three moods. |
| IF a mood has fewer than 10 valid titles, THEN | the rail shows the valid titles and flags the edition to the curation team. |
| IF the user taps "Show all picks", THEN | the unfiltered Spotlight rail opens, and the mood chip reads "All moods". |
| IF the user presses Play, THEN | playback starts and the play-start event is logged with the mood ID and curator ID. |

**Technical constraints (what not to build)**
- No external APIs: moods, tags and curator data come from the curated edition in the app only.
- No login: the mood picker is shown to everyone on app open. The A4 idea of "on login" is changed to "on app open" so the feature doesn't depend on a sign-in flow.
- useState only: the current mood lives in local state. No state library, no persistence layer. Mood resets to the picker on the next app open.
- No AI-generated text: mood descriptions and curator notes are approved human-written copy.

### 3. The Logistics

**Features out (from Won't have)**
- Personalised or learned moods (AI inference of mood from watch history).
- Mood as a search filter (A9 Advanced Filter Engine, cut this cycle).
- Full rollout of mood filtering across all search results (A4 full rollout, Next).
- Mood remembered across sessions (needs persistence, out of the useState-only constraint).

**Edge cases**
- **Unhappy path, empty mood:** the empty-mood message and the other three moods appear. The rail is never blank, and we never fall back to an unfiltered list silently.
- **Unhappy path, mood-tag mismatch:** if a title's mood tag is removed mid-edition, it drops from that mood at the next render and the edition is flagged.
- **Unhappy path, unavailable title:** a mood tile that fails to load shows "Not available right now" and the next curated pick for that mood.
- **Safety / hallucination guard:** no generated text. Mood labels, descriptions and curator notes are approved strings in the edition data. A title can only appear under a mood if a curator tagged it, so nothing is inferred by the system.

**Decision log**
1. **Mood on app open, not on login.** The A4 backlog item says "on login", but the technical constraint is no login, and mood should be a per-visit choice, not a stored preference. Trade-off: the picker shows to every user on every open, so it must be skippable with "Show all picks" to avoid friction for repeat users.
2. **Four moods, curator-tagged, no inference.** Four moods keep the choice to one tap and match what the persona describes (a feeling, not a genre). The system never infers a mood. Trade-off: a title can only show under a mood if a curator tagged it, so the curation team carries the tagging load every week.

**Evals (targets)**
1. **Accuracy:** 100% of titles shown under a mood carry that mood's curator tag, checked on every edition publish. Any mismatch is a failure.
2. **Time-on-task:** median time from app open to play start, for mood-sourced plays, is 3 minutes or less. Current browse-to-play time for the persona is 20 to 30 minutes.
3. **Safety triggers:** zero moods with a blank rail, zero titles shown without a curator tag, and zero generated strings on the mood screens, checked on every edition publish.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: `04-roadmap/prototype.html` (open in a browser). It demonstrates the mood entry flow: pick one of four moods, see the curator rail filtered to that mood, open a title, and confirm playback with mood and curator logged.
