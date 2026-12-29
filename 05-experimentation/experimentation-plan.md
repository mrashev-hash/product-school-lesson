# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

Before building the full watchlist and resume sync (A11), test whether cross-device sync moves cross-device completion for Casual Browsers. Run a v1 beta (A11a, one profile, mobile and Smart TV) against a randomized holdout for eight weeks, and make the go/no-go call on the full rollout (A11, Next) from that result.

_Inputs: hypothesis and metrics from `03-analytics/hypothesis-and-metrics.md`; scope from `04-roadmap/prd-and-prototype.md`._

_Mock assumptions for this exercise (no real data exists): completion baseline 30%; subscriber base 100,000; about 37,000 eligible Casual Browser profiles (37% of base). Replace all three with Analytics figures before launch._

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | For Casual Browsers, keeping watchlists and resume positions in sync across mobile and Smart TV will increase the share of started titles that are finished within 14 days (cross-device completion rate). Measured over eight weeks post-launch against a holdout. |
| Experiment design (A/B, etc.) | **Randomized A/B with a holdout.** Unit: profile (sync is per profile, so a household split by device would contaminate the test). Control: sync off, current behavior. Treatment: A11a v1 on. Split 50/50 among eligible Casual Browser profiles on mobile and Smart TV, with a beta cohort first, then the full sample. Duration: 8 weeks. Pre-launch: baseline the primary metric on the control group for [N] weeks. **The variant is one deliberate bundle:** watchlist sync, resume sync and the status UI ship together and are tested as one change. We do not claim per-feature attribution. Significance: 95% two-sided. **One pre-registered read at week 8.** No interim peeking or early stopping. |
| Primary metric | Cross-device completion rate: titles first started after exposure on one device and finished within 14 days. Denominator is identical in both arms. Target: [X%] relative lift. Baseline: **30% (mock assumption for this exercise; no real data)**. Replace with the Analytics figure. |
| Guardrail metrics | (1) Smart TV buffer drop-out rate (BUG-1042): treatment may not exceed control by more than [Z] points absolute. Baseline: _[not yet measured]_. (2) Casual Browser cancellation rate: treatment may not exceed control at all. |
| Release-safety gate (separate from guardrails) | Lost-change events and "Synced" shown while changes are pending. Target: zero. Any event blocks release or triggers rollback. |
| Mechanism check (reported with the primary, not decision-making) | Resume accuracy, which shows whether the sync mechanism works (BUG-1061 fix, target [Y%]). Sync-related support tickets (below 340 per quarter, target set with Support). |
| Decision rule (ship / kill / pivot) | Evaluated once, at the week-8 read. Thresholds are proposed and must be confirmed with Analytics before launch. **Ship** (move A11 full rollout to Now next cycle): at week 8, relative completion lift is at least [X%], the 95% confidence interval's lower bound is above zero, Smart TV drop-out has not risen more than [Z] points absolute, cancellation has not risen above control, and the release-safety gate is clean. **Roll back:** any lost-change or "Synced while pending" event at any point, or drop-out more than [Z] points above control at any point. Roll back to control and fix before further exposure. **Pivot:** completion lift is below [X%] or its CI includes zero, but resume accuracy is at or above [Y%]. The sync works and the completion lever is elsewhere, so revisit the Casual Browser persona and the Next items before scaling. **Otherwise:** no ship, and no pivot without a second pre-registered read. |

### Open items before this plan is final

| Gap | Why it matters | Owner / next step |
|---|---|---|
| No baselines for completion, resume accuracy, or drop-out rate | Every bracketed target depends on them | Request data from Analytics |
| Lift target [X%] and minimum detectable effect | Sets sample size and duration; eight weeks may be too short or too long | Set with Analytics once the baseline is known |
| Sample size not computed | Casual Browsers are 37% of the base. Illustrative at a 30% baseline: about 3,700 per arm for a 3-point lift, about 34,000 per arm for 1 point, before adjusting for correlated titles within a profile. A 1-point MDE may be unreachable in 8 weeks | Mock check: about 37,000 eligible profiles; ~15,000 needed (about 7,500 per arm with a 2x clustering allowance, an assumption), so the 10% lift is feasible. Replace with Analytics figures and set MDE from them |
| Persona not validated by interviews | The test is only informative for the segment it runs on | Tag interviews by segment |
| Finance's 20% revenue-loss forecast is unverified | It sets the stakes for the decision window | Ask Finance for the forecast |

## Findings & decision _(after running it)_

_Not yet run. Fill in after the eight-week read:_

- Primary result (treatment vs. control, with confidence interval):
- Guardrail results:
- Safety events (lost changes, false "Synced"):
- Decision (ship / kill / pivot) and the rule it met:
- What we'd change in the next iteration:
