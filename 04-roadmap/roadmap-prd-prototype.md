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

**Watchlist & Resume Sync (Now: A11a + A12)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The big picture

**Vision:** A title a viewer starts on one screen is waiting for them on the next, at the exact minute they stopped.

**Press release.** StreamLine Spotlight now keeps your watchlist and resume position in step across your phone and Smart TV. Save a film on the bus and it is on the couch when you get home. Pause a documentary at 40 minutes and it opens at 40 minutes on the other screen. Casual Browsers, who watch 2.3 times a week, no longer rebuild their place each time they switch devices.

Before this release, a title added on mobile never reached the TV, and a paused title restarted at 0:00 on any other device, so started titles were never finished (UXR-06, UXR-11, BUG-1058 Critical, BUG-1061). Smart TV playback stability is a separate fix and is not part of this release.

**Success metrics**
- **Primary:** cross-device completion rate (titles started on one device and finished within 14 days). Target: [X%] over baseline. Baseline not yet measured.
- **Leading:** resume accuracy, meaning the share of cross-device resumes that start within tolerance of the last paused position. Target: [Y%]. Baseline not yet measured.
- **Guardrail:** Smart TV buffer drop-out rate (BUG-1042). No increase vs baseline; target below [Z%]. Also Casual Browser cancellation rate, no increase vs a matched non-exposed baseline.

Why now: M3 segment data shows Casual Browsers churn 14 points less when Spotlight-exposed. The persona is not yet validated by interviews.

### 2. The details

**User stories**

1. **As a** Casual Browser on mobile, **I want** a title I save to appear on my Smart TV, **so that** I can start it on the big screen without searching for it again.
   - Saving on mobile adds the title to the TV watchlist for the same profile.
   - The save still applies if the TV was offline at the time, once it reconnects.
2. **As a** Casual Browser who paused a title on the TV, **I want** to resume it on mobile at the same spot, **so that** I don't restart something I already started.
   - Pausing saves the position.
   - Opening the title on the other device starts at the saved position.
   - If the saved position is past the end of the title, it starts at 0:00 with no error.
3. **As a** Casual Browser, **I want** to see whether my list is up to date, **so that** I trust a title I saved will still be there.
   - The watchlist shows "Synced [time]" after the last successful sync.
   - It shows "Waiting to sync (n)" while changes are queued.
   - It never shows "Synced" while changes are pending.

**Screens to build (exactly 3)**

1. **Entry point: title detail (mobile).** Title art and title name. A "Save to watchlist" button. A "Resume at 40:12" button, shown only when a saved position exists from another device. A "Waiting to sync" badge when a change is queued.
2. **Feature core: watchlist (both devices).** List of saved titles, each with a progress bar and saved time. A status line at the top: "Synced [time]" or "Waiting to sync (n)". A remove action per title. Opening a title uses the saved position.
3. **Success and confirmation.** After saving: "Saved. On your TV now," with the device name and a Done button. After resuming: "Resumed at 40:12 on mobile," with a Done button.

**Functional requirements (from Must Have)**

- **FR1.** A watchlist add or remove on one device appears on the other device for the same profile within [N] seconds when both are online. N is set with Engineering. The prototype shows the change instantly.
- **FR2.** A pause saves the position to within [tolerance] seconds. The same title opened on another device starts at that position in 100% of QA test cases.
- **FR3.** No lost changes. Any add, remove or resume saved offline is applied on reconnect, with zero losses across QA offline and online cycles.
- **FR4.** If a saved position is past the end of the title, the title starts at 0:00 with no error.
- **FR5.** Conflicting edits resolve by last write wins, using the timestamp. No title appears twice in the list after a merge, in 100% of QA cases.
- **FR6.** "Synced" is shown only when no changes are pending.

**Smart behaviours (If / Then)**

| Situation | Outcome |
|---|---|
| Title saved on mobile while the TV is off | Mobile shows "Waiting to sync (1)". The title appears on the TV once it reconnects. |
| Title saved on mobile while the TV is on and online | The title appears on the TV within the FR1 window, with no user action. |
| Title paused on TV at 40:12, then opened on mobile | Mobile starts at 40:12. |
| Saved position is past the end of the title | The title starts at 0:00. No error. |
| Same title removed on mobile and added on TV, both offline | Last write wins by timestamp. The title appears once. |
| Device offline for the whole session | No changes are lost. "Waiting to sync (n)" stays visible until reconnect. |

**Technical constraints (what not to build)**

- No external APIs, no real backend, no login. The prototype simulates two devices on one page with shared state, using `useState` only. A profile is a name selected in the prototype.
- No playback engine. A resume position is a stored timestamp.
- No changes to recommendations, search or autoplay.
- No Smart TV buffer fix.

### 3. The logistics

**Features out (from Won't Have)**

- Offline conflict handling beyond last write wins (A11 full rollout, Next).
- Smart TV buffer drop-out fix (A13, Next). Baseline only this cycle.
- Full rollout to all viewers (A11, Next). Beta with the Casual Browser cohort first.
- Autoplay volume (A14), Continue Watching cleanup (A15), recommendations, search and mood browsing (Cut or Later).

**Edge cases**

- **Device offline for days.** The queue grows and the status line shows the count. Nothing is dropped.
- **Device storage full.** Show "Can't save: storage full." Never drop a change silently.
- **Both devices edit the same title offline.** Last write wins. The viewer sees the final state, with no duplicate.
- **Safety and hallucination guard.** A "Synced" label or a resume time appears only when it is backed by a stored record. The Resume button is hidden when no saved position exists. Nothing in this feature is AI-generated.

**Decision log (2 scope-protecting choices)**

1. **Last write wins, not a merge screen.** A merge screen adds a decision the viewer does not need and would not fit the 3-week build. Revisit if QA finds lost edits.
2. **Resume opens at the saved spot automatically, with no prompt.** A prompt adds a tap to every resume. The misery is lost time, not a wrong resume. Revisit if the Casual Browser cohort reports wrong resumes.

**Evals (3 targets)**

1. **Accuracy:** share of cross-device resumes that start within [tolerance] seconds of the last paused position. Target [Y%]. Baseline not yet measured.
2. **Time-on-task:** seconds from opening the second device to playing the title at the saved spot. Target: under [N] seconds, set with Analytics.
3. **Safety triggers:** lost-change events and "Synced" shown while changes are pending. Target: zero in QA. Any non-zero result blocks release.

## Wireframes / prototype

Prototype: `04-roadmap/prototype.html` (single file, open in any browser; light and dark mode).

_What it demonstrates: the moment of misery end to end. A title saved on the phone appears on the Smart TV, a position paused on the TV resumes on the phone, and a change made offline shows "Waiting to sync" until reconnect._
