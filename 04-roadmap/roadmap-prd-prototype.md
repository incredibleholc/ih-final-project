# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Scope:** StreamLine Spotlight · 6 engineers · 2-month cycle. **Persona:** Engaged Casual Browsers. **Primary metric:** content searched then played (target +45%). **Guardrail:** daily active users.

**Backlog source:** The Lab 1 A1–A10 table is not in this repo, so the 11 rows below are my own proposed items, drawn from the AI synthesis, competitive analysis and strategic map. Replace them with the official table if you have it.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| SL1 | Spotlight Picks row: 10 hand-picked films a week with a curator note, on home | 4 | 2 | Quick Win | 70 Core | Now | Answers the Friday-night scroll directly; the fastest path to more "search then play" for casual browsers |
| SL2a | Mood collections v1: 6 curator-built collections (e.g., "Friday night, under 90 min") | 5 | 3 | Major Project | 70 Core | Now | Replaces near-identical rows with curated choice, the core of the M1 value proposition |
| SL2 | Mood collections full rollout: all collections, all markets, curator-ordered | 5 | 4 | Major Project | 70 Core | Next | Scales SL2a once v1 proves the primary metric moves |
| SL3 | Curator notes on title pages: "why this film matters" | 4 | 1 | Quick Win | 70 Core | Next | Adds the context the M2 persona goes to Reddit and critic newsletters for |
| SL4 | Mood and occasion search filters | 5 | 4 | Major Project | 70 Core | Later | Strong for search-then-play, but large and overlaps SL2; sequence after collections |
| SL5 | Remove duplicate titles from recommendation rows | 4 | 2 | Quick Win | 70 Core | Next | Duplicates are a named source of the scroll fatigue in the M2 pain statement |
| SL6 | Watchlist and resume-position sync fix | 3 | 4 | Time Sinker | 70 Core | Cut | Real defect, but it serves cross-device continuity, not the Casual Browser discovery problem this cycle |
| SL7 | Onboarding taste quiz | 3 | 3 | Time Sinker | 70 Core | Later | Targets the Mo. 0→1 drop, but the effort is high for a low-confidence lift |
| SL8 | Curator picks email digest | 3 | 2 | Fill-In | 20 Adjacent | Later | Extends curation to a new channel; a distraction until the on-platform picks prove out |
| SL9 | "Trending Now" row | 1 | 1 | Fill-In | 70 Core | Cut | Popularity-driven, the same browsing pattern that causes the problem; no strategic answer |
| SL10 | Festival and critic list import (Explore bet) | 4 | 4 | Major Project | 10 Explore | Later | Taps the critic and festival workaround users already use; unproven, so kept out of this cycle |

### Now

Capacity: 6 engineers over 2 months. One major project (v1 slice) plus one quick win.

- **SL2a Mood collections v1 (Core, major project v1).** Ships 6 curator-built collections on Spotlight home for Casual Browsers. **Done when:** all 6 are live by week 8 and content searched then played is reported per collection.
- **SL1 Spotlight Picks row (Core, quick win).** Ships a 10-film weekly curator row on home. **Done when:** the row is live for the casual-browser segment by week 4 and its click-to-play rate is tracked.

**Explore slot:** not used. SL10 is high impact (Value 4) but Effort 4, so it doesn't qualify as a quick win for the second slot.

### Next

- **SL2 Mood collections full rollout:** all collections in all markets, with curator-set ordering. Starts once SL2a shows the primary metric moving.
- **SL3 Curator notes on title pages:** scope is about 50 curator notes a week, attached to titles in the collections.
- **SL5 Duplicate-title fix:** scope is one dedupe rule applied across all recommendation rows.

### Later

- **SL4 Mood and occasion search filters.** Outcome: fewer abandoned searches. Source: M2 persona's 20–30 minute search-and-give-up pattern.
- **SL7 Onboarding taste quiz.** Outcome: better Month 0→1 retention. Source: M3 retention data showing the Mo. 0→1 drop.
- **SL8 Curator picks email digest.** Outcome: recovered lapsed subscribers. Source: AI synthesis, where a lapsed subscriber cancelled to follow a competitor's hand-picked emails.
- **SL10 Festival and critic list import (Explore).** Outcome: a test of whether festival and critic lists drive new play sessions. Source: M2 workaround list (critic newsletters, "best of" lists, r/TrueFilm).

### Cut List

| ID | Feature | Reason |
|---|---|---|
| SL6 | Watchlist and resume-position sync fix | Real defect, but a platform fix that doesn't address Casual Browser discovery this cycle. Hand to the platform team. |
| SL9 | "Trending Now" row | Popularity-driven browsing is the pattern causing the problem. It has no strategic answer. |

### Now lane mix (70 / 20 / 10)

Now lane, actual: **100 / 0 / 0** (both items are Core). The 70/20/10 target isn't met within this lane: the Now slot is capped at one major project plus one quick win, and no Adjacent or Explore item qualifies for it.

Full backlog (11 rows), for reference: **82 / 9 / 9** (9 Core, 1 Adjacent, 1 Explore).

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
