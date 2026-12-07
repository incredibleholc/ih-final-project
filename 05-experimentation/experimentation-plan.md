# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

StreamLine Spotlight tests whether a mood-based entry point to a curator-picked rail gets Casual Browsers to longer, more engaged sessions. The test is a two-arm A/B run, with 14 days of outcome data per user and a 2-month go/no-go decision window. Items marked **[TBD]** still need data before launch.

## What you're testing

| Element | Detail |
|---|---|
| **Hypothesis under test** | Casual Browsers who pick a mood on app open and see a curator-picked list will be more likely to reach 30+ minutes in a session, from 11% to 13% (+2 points) within 14 days. DAU is protected. |
| **Segment** | Casual Browsers (persona from M3). Assignment is at user level, and only users in this segment enter the test. |
| **Experiment design** | A/B, 50/50 split, two arms. Control is today's home (algorithmic rows, no rail, no mood picker). Variant is the full Spotlight mood flow: mood picker on app open, mood-filtered curator rail on home, title page, and play. |
| **Attribution limit** | The variant is one bundled treatment (A4 mood picker + A1 curator rail). A win shows the flow works. It does not show whether the mood step or the curator content drove it. A follow-up test is needed to split them, and is out of scope here. |
| **Primary metric** | **Sessions reaching 30+ min:** the share of Casual Browser sessions that last 30 minutes or more. Measured per user, first session in the 14-day window. |
| **Baseline (primary)** | **11%** for Casual Browsers, down from 19% six months ago (−8 points). |
| **Caveat on the primary** | A longer session is not always a better one. A mood picker could add browsing time without a play. The secondary metrics below check this. |
| **Secondary metrics** | Share of sessions with a play start (new; no baseline yet); content searched then played (baseline 34%, reported for continuity); median time from app open to play start; plays per user per 14 days. |
| **Guardrail metric** | **Daily active users**, must not drop. Second guardrail: **app opens with no play start in the same session**, to catch the mood picker adding friction. |
| **Minimum detectable effect** | +2 percentage points on the primary metric (11% → 13%). |
| **Sample size** | Two-sided α = 0.05, power 80%, per arm. At an 11% base, +2 points requires **4,141 Casual Browsers per arm**, or 8,282 in total. |
| **Significance threshold** | α = 0.05, two-sided. |
| **Duration** | Enrollment until both arms reach the sample size, plus 14 days of outcome window. Formula: (4,141 × 2 ÷ eligible Casual Browsers per day) + 14 days. Eligible daily traffic is the input for this calculation. |
| **Held constant** | App version, recommendation engine, notifications, onboarding, login flow, and content catalogue. Control and variant show the same titles. Only the home entry point and rail differ. |
| **Sample-ratio check** | Arm counts must be within 1% of 50/50. A larger imbalance invalidates the test before any result is read. |
| **Decision window** | 2 months from launch, aligned with the M3 decision window. |

## Decision rule

Decide on the primary metric after the full 14-day outcome window for every enrolled user, and after the sample-ratio check passes.

- **Ship** if **all** of these hold:
  - Primary lift is at least +2 percentage points (11% → 13%).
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
