# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Goal:** Engagement. Casual Browsers already subscribe but leave titles unfinished because watchlists and resume positions don't sync between mobile and Smart TV. The goal is to deepen adoption by getting them to finish what they start. Revenue protection is the reason it matters, not the metric we're moving, and it stays unverified until Finance confirms the forecast.

**Recommendation:** Launch Watchlist & Resume Sync (A11a + A12) as a **gated beta at launch tier M (targeted).** Give it to a randomized, profile-level cohort of eligible Casual Browsers on mobile and Smart TV, and hold out a matched control for eight weeks. Make the full-rollout decision (A11) at the week-8 read.

- **Channels (all owned, no paid or earned at beta):**
  1. **In-app message** on first open after sync is live on both devices, with the PRD confirmation copy ("Saved. On your TV now"). Treatment arm only.
  2. **Help-center article and support macro** for sync issues. Reaches viewers who search for sync help, including those who have already had problems with lost progress. The article is gated so control profiles do not see it while the holdout runs.
  3. **Launch email** to the treatment cohort's account address, sent the same day as the in-app message. Reaches them outside the app. Treatment arm only. Requires a consent check (see open items).
- **Launch size:** Beta cohort first, then the full eligible sample. Planning figure: about 37,000 eligible Casual Browser profiles (37% of a 100,000-subscriber base). _Mock figure from the experimentation plan, not real data; replace with the Analytics count before launch._
- **Split:** 50/50 treatment vs. control, by profile (sync is per profile, so a household split by device would contaminate the test). Control profiles receive no in-app message, no launch email, and no gated help content.
- **Timeline:**
  - **Week 1:** Analytics confirms baselines and builds the cohort. Support is briefed and the macro is ready.
  - **Week 2:** In-app copy, help article, and launch email are approved. Treatment arm receives the feature, the in-app message, and the email on the same day. This is the single beta start.
  - **Weeks 3–8:** Weekly checks on sync tickets, drop-out, and lost-change events. Rollback or pause if a trigger fires.
  - **Week 8:** One pre-registered read. No interim peeking.
- **Guardrails:** Smart TV buffer drop-out (BUG-1042): treatment may not exceed control by more than [Z] points, absolute. Casual Browser cancellation: treatment may not exceed control. These are read at week 8 except drop-out, which is read weekly.
- **Safety gate:** Zero lost-change or false "Synced" events. A lost change is a watchlist add or resume write that is absent on the other device after the sync interval, logged by Engineering as an event and reported weekly by Analytics.
- **Why this shape:** The sync failure is the Critical defect behind the Casual Browser "couldn't finish" problem (BUG-1058, UXR-06, UXR-11). A capped beta measures whether sync moves cross-device completion before the full build (A11) is committed.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| **North star:** Cross-device completion rate (titles started on one device and finished within 14 days) | _Not yet measured_ (30% is a mock exercise assumption) | [X%] relative lift over control | Week 8 post-launch, treatment vs. control |
| **Leading:** Resume-position accuracy (cross-device resumes that start within tolerance of the last pause; BUG-1061 fix) | _Not yet measured_ | [Y%] of resumes | Weekly from beta start; read at week 8 |
| **Leading:** Sync-related support tickets per quarter (watchlist + resume) | 340+ per quarter (BUG-1058) | Below 340; exact target set with Support | Quarterly, with a weekly check during beta |
| **Guardrail:** Smart TV buffer drop-out rate (BUG-1042) | _Not yet measured_ | Treatment no more than [Z] points above control, absolute | Weekly through beta; checked at week 8 |
| **Guardrail:** Casual Browser cancellation rate | _Not yet measured_ | Treatment no higher than control | Week 8 post-launch only (lagging, not an early warning) |
| **Safety gate:** Lost-change events and "Synced" shown while changes are pending | n/a | Zero | Weekly; any event triggers immediate rollback to control |

## Bad signals and actions

| Signal | Cadence | Action |
|---|---|---|
| Any lost-change or false "Synced" event | Weekly, and immediately when reported | **Roll back** treatment to control and fix before further exposure |
| Smart TV drop-out more than [Z] points above control in any week | Weekly | **Pause** the beta and investigate before resuming |
| Cancellation above control | Week 8 only | Part of the week-8 decision, not an early warning |

## Open items before this file is final

| Gap | Why it matters | Owner / next step |
|---|---|---|
| Names for every owner: PM (plan, beta setup, week-8 read), Marketing or Product Marketing (in-app copy, help article, launch email), Support lead (macro and team brief), Analytics (baselines and weekly tracking), Finance (20% forecast) | A plan with no named owner is the most common GTM failure | [Names needed before sign-off] |
| No Analytics baselines for any KPI | Every bracketed target and the lift test depend on them | Request completion, resume, drop-out and cancellation data from Analytics |
| Lift target [X%], resume target [Y%], drop-out tolerance [Z] | Sets sample size and whether eight weeks is enough | Set with Analytics once baselines exist |
| Holdout enforcement | Control must receive no in-app message, email, or gated help content, or the test is contaminated | Analytics and Engineering confirm the assignment is enforced in each send list and in help-content gating |
| Email consent | The launch email assumes Casual Browsers are opted in to this kind of email. If not, it cannot go out | Marketing Ops or Legal confirms whether it is marketing or service email and that opt-in covers it |
| Lost-change event definition | The safety gate cannot run unless Engineering logs the event | Engineering confirms the event can be logged; Analytics reports it weekly |
| Support target for sync tickets | 340+ is the current number; no target yet | Set with Support |
| Finance's 20% subscription revenue-loss forecast is unverified | It sets the stakes for the launch timing | Ask Finance for the forecast |
| Casual Browser persona not validated by interviews | The beta only tests the bet on the segment it runs on | Tag interviews by segment; get cross-device data by segment |
