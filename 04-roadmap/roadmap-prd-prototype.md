# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Clickable version: `04-roadmap/roadmap.html`. The PRD sprint lands in `prd-and-prototype.md`.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck.

## Strategic anchors (from M2/M3)

- **Persona:** **Casual Browsers** (M3): mobile and Smart TV viewers at 2.3 sessions/week, 37% of the base. Not yet validated by interviews; no interview is tagged to this segment.
- **Primary success metric:** Cross-device completion rate (titles started on one device and finished within 14 days). Target [X%], baseline not yet measured. Resume accuracy is the leading indicator.
- **Moment of misery:** The watchlist and resume position don't follow the viewer between mobile and TV, so started titles never get finished (UXR-06, UXR-11, BUG-1058, BUG-1061). This is heavy-viewer interview evidence, not yet confirmed for Casual Browsers.
- **Guardrails:** Smart TV buffer drop-out rate (BUG-1042) and Casual Browser cancellation rate.
- **Team and cycle:** 2 engineers, 1 designer, 3-week sprint. Goal: increase activation and retention.

Only features that move the primary metric can score Value 5.

## Recommendation

Spend this cycle's build capacity on watchlist sync (A11a) and resume sync (A12), which move cross-device completion. The Smart TV buffer drop-out fix (A13) is a guardrail, so it moves to Next, and this cycle we only instrument and baseline it. **This changes my earlier draft,** which put the drop-out fix in Now. Two engineers can't build sync and the playback fix in one three-week sprint, and the lane rules allow one major project in Now.

## Roadmap

### Scoring

**Method.** Value (1 to 5) comes from bug severity and volume, interview breadth, and link to the primary metric or guardrails. Interview-only items cap at 3. Effort (1 to 5) is a PM estimate and is **not yet sized by engineering**. Quadrant follows the team rule: Value 4 or 5 is high, Effort 1 or 2 is low. Bucket: 70 Core, 20 Adjacent, 10 Explore.

**Overrides of the generic ranking:**
1. Discovery is not in Now, although interview volume makes it the broadest complaint. Interview volume is not business impact, and the M3 bet is sync.
2. Items A16 (search) and A17 (recommendation de-duplication) are High or Medium bugs. Under the quadrant rule they score Value 3, Effort 3, so they are Time Sinkers and go to Cut. If you want BUG-1091 back, change the rule rather than the score.
3. The 20% revenue loss drives no score. It is an unverified Finance figure.
4. Competitor-driven items score low. Only YouTube is evidenced (UXR-08).

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1 | Spotlight Curated Rail | 2 | 2 | Fill-In | 70 Core | Later | Curated-pick evidence (UXR-04, UXR-10) is thin, and it doesn't touch the sync failure. |
| A2 | "Why You'll Love This" Label | 3 | 3 | Time Sinker | 70 Core | Cut | AI reason copy has no evidence that it helps viewers finish titles. |
| A3 | Hidden Gem Badge | 2 | 1 | Fill-In | 70 Core | Later | Cheap, but it doesn't link to cross-device completion. Origin is M3 data with no interview. |
| A4 | Mood-Based Entry Point | 3 | 4 | Time Sinker | 70 Core | Cut | Needs tagging of about 15,000 titles, and the evidence is interview-only. Revisit once Casual Browsers are validated. |
| A5 | Personalized Spotlight Queue | 3 | 4 | Time Sinker | 10 Explore | Cut | An unproven AI model per taste profile that doesn't address the sync failure. |
| A6 | Spotlight Digest Email | 2 | 2 | Fill-In | 20 Adjacent | Later | A retention channel with no research evidence. It can be revisited for retention later. |
| A7 | Curator Profiles | 2 | 3 | Time Sinker | 10 Explore | Cut | A single interview quote, for a new follow-based feature. |
| A8 | Watch Party (Spotlight) | 1 | 4 | Time Sinker | 10 Explore | Cut | Sales origin only; no M2 or M3 evidence. |
| A9 | Advanced Filter Engine | 2 | 2 | Fill-In | 70 Core | Later | Decade, language and runtime filters don't fix descriptive search (BUG-1080). |
| A10 | Offline Download | 2 | 5 | Time Sinker | 20 Adjacent | Cut | Licensing and storage cost; sales origin only. |
| A11a | Watchlist sync, v1 (one profile, mobile and Smart TV) | 5 | 3 | Major Project | 70 Core | **Now** | Fixes the Critical BUG-1058 and the moment of misery (UXR-06). Moves the primary metric. |
| A11 | Watchlist sync, full rollout | 5 | 4 | Major Project | 70 Core | Next | Adds all viewers and offline conflict handling after v1 is proven. |
| A12 | Resume position sync | 4 | 2 | Quick Win | 70 Core | **Now** | Moves the leading indicator (resume accuracy; BUG-1061). Effort 2 assumes it reuses A11a's store. |
| A13 | Smart TV buffer drop-out fix (Tizen 2021+) | 4 | 4 | Major Project | 70 Core | Next | Guardrail (BUG-1042, 7 of 10 repro). Must not worsen; not sized for this sprint. |
| A14 | Autoplay trailers respect volume | 2 | 1 | Fill-In | 70 Core | Later | BUG-1077 (Medium) is real, but it doesn't move the primary metric. |
| A15 | Continue Watching hides finished titles | 2 | 1 | Fill-In | 70 Core | Later | BUG-1121 (Low). A cleanup item. |
| A16 | Descriptive search | 3 | 3 | Time Sinker | 70 Core | Cut | BUG-1080 (Medium); UXR-07. Real, but not on the completion path this cycle. |
| A17 | "Because you watched" de-duplication | 3 | 3 | Time Sinker | 70 Core | Cut | BUG-1091 (High); UXR-02. Real, but not on the completion path this cycle. |
| A18 | Faster cold start on older TVs | 2 | 4 | Time Sinker | 70 Core | Cut | BUG-1110 (Medium). Heavy engineering for a Medium item. |
| A19 | Subtitle drift on titles over 90 minutes | 1 | 2 | Fill-In | 70 Core | Later | BUG-1099 (Low). Hygiene. |
| A20 | Grey cover-art placeholders | 1 | 2 | Fill-In | 70 Core | Later | BUG-1104 (Low). Hygiene. |

### Now

Two slots: one major project and one quick win, both Core.

- **A11a · Watchlist sync, v1 (major project).** *Ships:* one watchlist per profile that can be added to and read from mobile and Smart TV. *Done when:* in QA, an add on one device appears on the other across the device pairs we support, and the current sync-ticket count is recorded as the baseline. Target: end of week 3.
- **A12 · Resume position sync (quick win).** *Ships:* the resume position is saved per title and read on the other device. *Done when:* a title paused on the TV resumes at the same position on mobile in QA, and resume accuracy is measured against a tolerance. The tolerance is not yet set; set it with Analytics before the sprint starts. Dependency: A12 needs A11a's store, so if A11a slips, A12 slips too.
- **Not a lane item: guardrail baseline.** Instrument and baseline the Smart TV buffer drop-out rate (BUG-1042) and the Casual Browser cancellation rate. No build work. Without these baselines, no target can be measured.

### Next

- **A11 · Watchlist sync, full rollout.** Extend the v1 sync to all viewers and handle conflicts when both devices edit offline.
- **A13 · Smart TV buffer drop-out fix.** Reproduce the 7-of-10 Tizen 2021+ failure, then fix the drop to the home screen after about 60 seconds of buffering. Verify against the guardrail baseline.

### Later

- **A1 · Curated rail.** Outcome: a hand-picked start for viewers who scroll without choosing. *Request origin:* UXR-04, UXR-10.
- **A3 · Hidden Gem Badge.** Outcome: surface under-watched, high-quality titles. *Request origin:* M3 data, no interview.
- **A6 · Digest email.** Outcome: weekly picks to re-engage lapsed viewers. *Request origin:* M3 retention.
- **A9 · Advanced filters.** Outcome: narrow browsing by decade, language and runtime. *Request origin:* Engineering.
- **A14 · Autoplay volume.** Outcome: trailers respect the viewer's volume setting. *Request origin:* BUG-1077, UXR-05.
- **A15 · Continue Watching cleanup.** Outcome: finished titles leave Continue Watching at once. *Request origin:* BUG-1121.
- **A19 · Subtitle drift.** Outcome: subtitles stay in sync on long titles. *Request origin:* BUG-1099.
- **A20 · Cover-art placeholders.** Outcome: no grey placeholders on slow connections. *Request origin:* BUG-1104.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A2 | "Why You'll Love This" Label | Time Sinker. AI copy with no evidence that it helps finishing. |
| A4 | Mood-Based Entry Point | Time Sinker. Needs catalog tagging; interview-only evidence. Revisit after Casual Browsers are validated. |
| A5 | Personalized Spotlight Queue | Time Sinker, Explore bet. An unproven AI model that doesn't address the sync failure. |
| A7 | Curator Profiles | Time Sinker, Explore bet. One interview quote behind a new follow feature. |
| A8 | Watch Party | Time Sinker, Explore bet. Sales origin only; no M2 or M3 evidence. |
| A10 | Offline Download | Time Sinker, Adjacent. Licensing and storage cost; sales origin only. |
| A16 | Descriptive search | Time Sinker. Real (BUG-1080), but not on the completion path this cycle. |
| A17 | "Because you watched" de-duplication | Time Sinker. Real (BUG-1091, High), but not on the completion path this cycle. |
| A18 | Faster cold start | Time Sinker. Heavy engineering for a Medium item. |

### Now lane mix (70 / 20 / 10)

**Actual Now lane: 100 Core / 0 Adjacent / 0 Explore.** The 70/20/10 mix is a portfolio target, not a per-lane rule. The 20 and 10 slots are empty because no Adjacent or Explore item scores Value 4 or 5 with the effort this team can absorb. Both Now items are Core because they fix the Critical sync failure and its leading indicator.

## PRD snippets

**Scenario: cross-device watchlist and resume (Now #1 and #2)**

- **Problem:** Viewers who start a title on one device can't continue it on another. The watchlist doesn't sync between mobile and Smart TV, and resume resets to 0:00 (UXR-06, UXR-11, BUG-1058, BUG-1061).
- **Target user:** Casual Browsers (M3). *Pending validation:* no interview is tagged to this segment. Heavy viewers such as Priya (UXR-01) are the secondary user.
- **Why now:** BUG-1058 is Critical with 340+ tickets this quarter. The competitor-trial risk in the problem hook is not in the research and is unverified.
- **Proposed solution:** One watchlist and one resume position per profile, shared across mobile and Smart TV.
- **Success metrics:** North-star: cross-device completion rate. Leading: resume accuracy; sync-related tickets below the current 340+ per quarter. Guardrails: Smart TV buffer drop-out rate, Casual Browser cancellation rate.
- **Non-goals:** Recommendation changes (#7), search (#6), autoplay behaviour (#4). Playback is covered only as a guardrail fix (#3), not as part of this bet.
- **Risks and open questions:** The BUG-1061 "top driver" claim is unverified. Effort is not engineering-validated. The persona is not validated by interviews. Interview coverage of sync is thin (UXR-06 and UXR-11 in a sample of 11).

## Wireframes / prototype

_Not started. No prototype exists yet. Add a link here once one is built and shared._
