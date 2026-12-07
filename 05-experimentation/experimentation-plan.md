# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

StreamLine Spotlight tests whether a mood-based entry point to a curator-picked rail gets Casual Browsers to a first play faster than today's algorithmic home. The test is a two-arm A/B run for 14 days of outcome data per user, with a 2-month go/no-go decision window. Items marked **[TBD]** need data that isn't in the repo yet and must be filled in before launch.

## What you're testing

| Element | Detail |
|---|---|
| **Hypothesis under test** | Casual Browsers who pick a mood on app open and see a curator-picked list will reach a first play faster than Casual Browsers on the algorithmic home, measured by the share of sessions that start a play within 5 minutes of opening the app, within 14 days. DAU is protected. |
| **Segment** | Casual Browsers (persona from M3). Assignment is at user level, and only users in this segment enter the test. |
| **Experiment design** | A/B, 50/50 split, two arms. Control is today's home (algorithmic rows, no rail, no mood picker). Variant is the full Spotlight mood flow: mood picker on app open, mood-filtered curator rail on home, title page, and play. |
| **Attribution limit** | The variant is one bundled treatment (A4 mood picker + A1 curator rail). A win shows the flow works. It does not show whether the mood step or the curator content drove it. A follow-up test is needed to split them, and is out of scope here. |
| **Primary metric** | **Play-start rate within 5 minutes:** the share of sessions (per user, first session per 14 days) that start a play within 5 minutes of app open. Replaces "content searched then played", which only counts plays that follow a search, so a mood → rail → play path would not register. |
| **Baseline (primary)** | **[TBD]:** measure the play-start-within-5-minutes rate for Casual Browsers in the control arm over the 14 days before launch. The 34% content-searched-then-played rate is not a baseline for this metric. |
| **Secondary metrics** | Content searched then played (the M3 metric, baseline 34%, reported for continuity); median time from app open to play start; plays per user per 14 days. |
| **Guardrail metric** | **Daily active users**, must not drop. Second guardrail: **app opens with no play start in the same session**, to catch the mood picker adding friction. |
| **Minimum detectable effect** | +2 percentage points on the primary metric. Matches the number this brief was pressure-tested against. |
| **Sample size** | Two-sided α = 0.05, power 80%, per arm. At a 34% base, +2 points requires **8,927 Casual Browsers per arm**. If the primary baseline turns out different from 34%, recompute with the same formula before launch. **[TBD]:** recalculate once the real primary baseline is known. |
| **Significance threshold** | α = 0.05, two-sided. This replaces the earlier "p = 0.03", which would require about 10,300 per arm and gave only about 74% power at 8,927. |
| **Duration** | Enrollment until both arms reach the sample size, plus 14 days of outcome window. Formula: (8,927 × 2 ÷ eligible Casual Browsers per day) + 14 days. **[TBD]:** eligible daily traffic. Example: at 1,000 eligible users per day, about 18 + 14 = 32 days. |
| **Held constant** | App version, recommendation engine, notifications, onboarding, login flow, and content catalogue. Control and variant show the same titles. Only the home entry point and rail differ. |
| **Sample-ratio check** | Arm counts must be within 1% of 50/50. A larger imbalance invalidates the test before any result is read. |
| **Decision window** | 2 months from launch, aligned with the M3 decision window. |

## Decision rule

Decide on the primary metric after the full 14-day outcome window for every enrolled user, and after the sample-ratio check passes.

- **Ship** if **all** of these hold:
  - Primary lift is at least +2 percentage points.
  - The 95% confidence interval for the lift has a lower bound above 0.
  - Variant DAU is no more than 1% below control (non-inferiority).
  - The app-opens-without-play rate in the variant is no more than 2 points above control.
- **Kill** if **either** of these holds:
  - DAU in the variant is more than 1% below control, with the 95% CI excluding 0.
  - The primary lift is 0 or below, with the 95% CI upper bound below +2 points, after full enrollment.
- **Extend once** if neither ship nor kill is met. Run until the 2-month decision window closes, then decide on the same rules. If still undecided, do not ship.
- **Invalid** if the sample-ratio check fails. Fix assignment and rerun. Do not read the result.

## Findings & decision _(after running it)_

_Not yet run. Fill in: arm sizes and sample-ratio check; primary lift with 95% CI; DAU and app-opens-without-play results; ship, kill, extend or invalid, citing the rule above._
