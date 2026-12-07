# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scope:** StreamLine Spotlight · Scenario A backlog (A1–A10) · 6 engineers · 2-month cycle. **Persona:** Engaged Casual Browsers. **Primary metric:** sessions reaching 30+ min (baseline 11%, target +2 points). **Guardrail:** daily active users.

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

- **A1 Spotlight Curated Rail (Core, quick win).** Ships a hand-picked homepage rail that bypasses the algorithm, for the casual-browser segment. **Done when:** the rail is live by week 4 and sessions reaching 30+ min is tracked against it.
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

**Spotlight Curated Rail (A1)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The Big Picture

**Vision:** Casual Browsers open StreamLine and find a film worth playing in under three minutes, from picks a named curator stands behind.

**Press release.** Casual Browsers spend 20 to 30 minutes scrolling near-identical algorithmic rows on a Friday night, then give up, rewatch something familiar, or leave for Letterboxd, Reddit and JustWatch. The Spotlight Curated Rail puts a hand-picked row of films above those rows on home. Each tile names the curator who chose it and gives a one-line note on why it's there, and one tap opens the title page with a play button.

The rail is built for the moment the persona is stuck in. Curators, not the recommender, set the order, so the rail doesn't repeat the lists people already distrust. The curator profile tells the user who is behind each pick, which is the trust signal the M2 interviews asked for, so a Casual Browser can decide in one tap instead of cross-checking ratings sites.

**Success metrics**
- **Primary:** sessions reaching 30+ min, from 11% today to 13% (+2 points) within the 2-month decision window.
- **Guardrail:** daily active users must not drop from current baseline.

### 2. The Details

**User stories**

1. **As a** Casual Browser on a Friday night, **I want** a short list of films a curator has picked **so that** I can choose one in a few minutes instead of scrolling for 20 to 30.
   - *Acceptance:* The rail appears above the algorithmic rows on home for the Casual Browser segment. It shows 10 tiles. Each tile shows the title, year, runtime and curator name.
2. **As a** Casual Browser unsure about a pick, **I want** to see who chose it and why **so that** I trust it enough to press play.
   - *Acceptance:* Each tile carries a one-line curator note. Tapping the curator name opens a curator profile with a photo, a bio, a byline and that curator's picks in the library. The profile is reachable from the tile in one tap.
3. **As a** Casual Browser who has found a film, **I want** to start it in one tap **so that** I don't leave to check JustWatch or Letterboxd.
   - *Acceptance:* Tapping a tile opens the title page with the play button visible without scrolling. Play starts within 2 seconds on a standard connection. Titles unavailable in the user's region are not shown on the rail.

**Screens to build (exactly 3)**

1. **Entry point: Home with the rail.** Spotlight rail header ("Picked by curators"); 10 horizontal tiles (poster, title, year, runtime, curator name); a "See all" link; a weekly edition date; the algorithmic rows below, unchanged.
2. **Feature core: Title page with curator context.** Title, year, runtime, the curator's one-line note, a curator byline with a tap target to the profile, a Play button above the fold; a curator profile sheet (photo, bio, byline, 3 picks).
3. **Success / confirmation: Playback started.** A confirmation strip ("Playing · Picked by [curator]"), a Back to Spotlight link, and the event recorded for the rail tile (impression, tap, play start).

**Functional requirements** (from Must have)
1. The rail renders above all algorithmic rows for users in the Casual Browser segment, and for no other segment, on every home load.
2. Rail order is fixed by the curator's edition; no algorithmic ranking is applied within the rail.
3. Every tile opens its title page in one tap, and that page exposes the Play button without scrolling.
4. Every tile and curator name has a profile reachable in one tap; a profile lists the curator's name, byline, bio and 3 picks.
5. The rail logs impression, tile tap and play start, each tagged with segment and curator ID, and sends them to the existing analytics pipeline.
6. Each tile shows a title, year, runtime and curator name; no tile renders with a missing field.
7. The rail shows a weekly edition date, and the edition changes at least once every 7 days.

**Smart behaviors**

| Situation | Outcome |
|---|---|
| IF user is in the Casual Browser segment, THEN | the rail renders above the algorithmic rows on home. |
| IF user is not in the segment, THEN | the rail is hidden and home is unchanged. |
| IF a tile is tapped, THEN | the title page opens with the Play button above the fold. |
| IF a curator name or byline is tapped, THEN | the curator profile sheet opens, with the curator's 3 picks. |
| IF a title is unavailable in the user's region, THEN | it is removed from the rail at render time and the rail shows the next curated pick. |
| IF the rail has fewer than 10 valid titles, THEN | the rail shows the valid titles, and the edition is flagged to the curation team. |
| IF the user presses Play, THEN | playback starts and the play-start event is logged with the tile's curator ID. |

**Technical constraints (what not to build)**
- No external APIs: the prototype and any build use the curated edition data in the app only.
- No login: the rail and profiles are readable without sign-in.
- useState only: no state library, no data fetching layer; the rail is driven by local state.
- No AI-generated text anywhere on the rail: curator notes and bios are written by people.

### 3. The Logistics

**Features out (from Won't have)**
- Algorithmic ordering inside the rail (A5).
- Mood filter and mood entry point (A4 full rollout).
- Digest email (A6).
- AI "Why You'll Love This" labels (moved to Won't, pending the trust check).
- Watch Party, offline download (out of scope for Spotlight this cycle).

**Edge cases**
- **Unhappy path, empty edition:** if the curated edition is empty for a segment, the rail is hidden. It never falls back to an algorithmic list.
- **Unhappy path, dead tile:** a title that fails to load shows a "Not available right now" message and the next curated pick. It never shows a blank tile.
- **Unhappy path, curator leaves:** a profile for a curator who has left still displays their picks, labelled "Former curator", and the rail edition is flagged for a new curator.
- **Safety / hallucination guard:** no generated text appears on the rail. Every curator note and bio is an approved human-written string in the edition data; the prototype and build reject any tile without an approved note.

**Decision log**
1. **Curator-set order, not algorithmic.** The persona has spent 20 to 30 minutes distrusting algorithmic rows; any algorithm inside the rail would reproduce the misery we are removing. Trade-off: the team must staff a weekly edition.
2. **No AI-written copy on the rail.** The AI synthesis says users trust human curation over algorithmic suggestions. AI labels would contradict that and are held out of this cycle. Trade-off: the rail has less personalisation than the A2 label would have given.

**Evals (targets)**
1. **Accuracy:** 100% of rail tiles resolve to a playable title in the user's region, checked daily. Any dead tile is a failure.
2. **Time-on-task:** median time from home load to play start, for rail-sourced plays, is 3 minutes or less. Current browse-to-play time for the persona is 20 to 30 minutes.
3. **Safety triggers:** zero rail tiles with missing curator attribution or non-approved copy, and zero algorithmic items inside the rail, checked on every edition publish.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: `04-roadmap/prototype.html` (open in a browser). It demonstrates the core moment-of-misery flow: a curator rail on home, one tap to a title page with curator context and a Play button, a curator profile, and a playback confirmation with rail events logged.
