# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on 11 viewer interviews, one focus group (6 participants), 10 bug reports, and segment data showing Casual Browsers churn 14 points less when Spotlight-exposed, I believe that **keeping watchlists and resume positions in sync across mobile and Smart TV** for **Casual Browsers** will result in **more started titles being finished**, as measured by a **[X%] increase in cross-device completion rate** (titles started on one device and finished within 14 days). I will protect **Smart TV buffer drop-out rate** and **Casual Browser cancellation rate** and will make a go/no-go decision after **eight weeks post-launch, against a matched non-exposed baseline**.

_Drafting notes:_
- _The hypothesis is scoped to sync and resume. Playback (BUG-1042) is a guardrail, not the bet, because drop-outs are still a precondition for completion._
- _Persona is Casual Browsers (2.3 sessions/week, 37% of base), chosen over the M2 "loyal" persona because the segment data shows the largest LTV pool and the churn effect. This is a recommendation pending confirmation. The M1 problem hook and value proposition still say "loyal" and need to be updated to match._
- _The only placeholder left is [X%], which needs a completion baseline from Analytics._

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| **Cross-device completion rate:** share of titles started on one device that are finished within 14 days | North-star | [X%] over baseline. Baseline: _[not yet measured]_ | Measures the outcome the problem hook names: viewers finish what they start. Ties directly to the "couldn't finish" complaints in UXR-06 and UXR-11. |
| **Resume-position accuracy:** share of cross-device resumes that start within a set tolerance of the last paused position | Leading indicator | [Y%] of resumes. Baseline: _[not yet measured]_ | Fastest signal that the BUG-1061 fix works. It moves before completion does. |
| **Sync-related support tickets per quarter** (watchlist + resume) | Leading indicator | Below the current 340+ per quarter (BUG-1058). Target: _[set with Support]_ | Operational proof the Critical bug is resolved, and an early warning if it regresses. |
| **Smart TV buffer drop-out rate:** sessions that return to the home screen after buffering | Guardrail | No increase vs. baseline; target below [Z%]. Baseline: _[not yet measured]_ | BUG-1042 reproduces in 7 of 10 attempts on Samsung Tizen 2021+. The sync fix must not hide or worsen it. |
| **Casual Browser cancellation rate** (mobile + Smart TV users) | Guardrail | No increase vs. matched non-exposed baseline | The business risk behind the hypothesis. Watch it so the win isn't offset by churn. |

## Open items before this file is final

| Gap | Why it matters | Owner / next step |
|---|---|---|
| No analytics baselines for any metric | Every bracketed target depends on them | Request completion, resume and drop-out data from Analytics |
| Finance's projected 20% subscription revenue loss is unverified | It is the strategic crisis in `problem-hook.md` §2, and it sets the stakes for the decision window | Ask Finance for the forecast behind the 20% figure |
| BUG-1061 as "top driver" of couldn't-finish complaints is copied from the bug report | If wrong, the resume fix may be less important than assumed | Check against complaint or support data |
| Casual Browser persona is not yet validated by the interviews | The segment data supports it, but no interview is tagged to this segment, and Priya (UXR-01) is a heavy viewer, not a Casual | Tag interviews by segment, and get cross-device data by segment from Analytics |
| Interview coverage of sync is thin (UXR-06, UXR-11 in a sample of 11) | Qualitative support for the bet is limited | Test the hypothesis with quantitative data before committing a full build |
