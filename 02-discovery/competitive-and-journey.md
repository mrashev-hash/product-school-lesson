# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** Casual Browsers: mobile and Smart TV viewers who need to decide what to watch next (2.3 sessions/week, 37% of the base, per the M3 segment data). Interview evidence comes from heavier viewers (UXR-01, UXR-12, UXR-06, UXR-11, UXR-08). No interview is tagged to Casual Browsers yet, so the segment is not yet validated by interviews.

- **Goal, what is this user ultimately trying to achieve?:** Find something worth watching quickly, then watch it through to the end, on whichever device they are using.

- **Friction, the main barrier (moment of misery) stopping them:** Discovery breaks down. With roughly 15,000 titles, search only matches exact titles and recommendations feel repetitive, so users scroll for a long time and start nothing. When they do start, progress does not carry across devices and TV playback can drop to the home screen.

- **External tools the user is forced to use:**
  - **YouTube.** Raj (UXR-08) switched to it after playback froze and dropped to the home screen (BUG-1042). It is the only competitor named in the research.
  - **A competitor's hand-picked emails.** One lapsed subscriber cited these as the reason to keep watching elsewhere.
  - **Friends and word of mouth.** Several participants prefer human curation or recommendations from friends to in-product recommendations.
  - _[UNVERIFIED: Netflix, Apple TV, and Prime Video are plausible alternatives but are not named in the research. Treat them as hypotheses until a participant confirms them. The lapsed subscriber (UXR-04) names no service, and the research doesn't say which features pull users away.]_

- **The process, the 3–5 manual steps they take:**
  1. Open the app and scroll the catalog looking for something, using search only if they already know the title.
  2. Give up on in-app recommendations, often after several "Because you watched" rows from the same franchise (BUG-1091).
  3. Ask a friend, check a curated list, or open another app.
  4. Start a title on the TV. Playback may buffer, drop to the home screen after about 60 seconds, and autoplay trailers may play at full volume (BUG-1042, BUG-1077).
  5. Switch to mobile or another device to continue. Watchlist and resume position do not follow them, so they restart or lose their place (BUG-1058, BUG-1061).

- **Core frustration, where the process feels most "broken":** Step 5. The user has already chosen something and started it, so the failure costs them progress they have already invested. Steps 1–2 stop viewing from starting, but step 5 makes them lose titles they already started. The synthesis ranks discovery as the broader gap, but the sync failure is the sharper defect (Critical, BUG-1058).

- **The evidence, a quote or behavior from the research:**
  - *Behavior:* Viewers scroll for a long time and watch nothing (UXR-01, UXR-12).
  - *Behavior:* Resume position resets to 0:00 on another device, so titles never get finished (UXR-11, BUG-1061).
  - *Behavior:* Several users switched to another app after playback dropped to the home screen (UXR-08, BUG-1042).
  - *Behavior:* 3 of 6 focus-group participants reported choice anxiety (aggregate focus group).
  - *Quote (Nadia, 48, UXR-11):* "I paused a documentary at 40 minutes on my tablet. Next day on the TV it started from zero. Couldn't find where I was. Never finished it."

- **Journey map, a shareable link or the map file you committed:**

  | Stage | What the user does | Where it breaks | Evidence |
  |---|---|---|---|
  | 1. Browse | Scrolls the catalog, tries search | Search misses descriptive queries; choice overload | UXR-01, UXR-12, BUG-1080 |
  | 2. Choose | Relies on "Because you watched" rows, or asks friends and other apps | Repetitive recommendations; no mood-based browsing | BUG-1091, interview data |
  | 3. Start on TV | Presses play on Smart TV | Buffer stall returns to home screen; trailers blast at full volume | BUG-1042, BUG-1077, UXR-05, UXR-08 |
  | 4. Switch device | Picks up on mobile or another screen | Watchlist does not sync; resume resets to 0:00 | BUG-1058 (Critical), BUG-1061, UXR-06, UXR-11 |
  | 5. Finish or leave | Finishes the title, or leaves for another app | Unfinished titles; Continue Watching shows finished titles for up to 48 hours | BUG-1121 (Low) |

  _Map status: text draft only. Not yet a shareable link or a design file. The interview notes are not in the repo, so the stages above are built from the synthesis and the bug reports._

## Future-state journey (Exercise 2 target)

Built from the Exercise 1 executive summary. Each stage replaces a current workaround with an in-product step. These are design hypotheses to test, not validated outcomes.

**Persona:** Casual Browser on mobile and Smart TV (2.3 sessions/week, 37% of the base) who wants to find something worth watching and finish it. [Segment not yet validated by interviews.]

| Stage | Today's workaround | Future-state step | What it must fix | Evidence |
|---|---|---|---|---|
| 1. Browse | Scrolls the catalog for twenty minutes and closes the app | Mood and occasion rows (e.g. "quiet Sunday") plus natural-language search | Descriptive search (BUG-1080) and mood browsing | UXR-01, UXR-07, UXR-09 |
| 2. Choose | Gives up on "Because you watched," then asks friends or checks a curated list | A varied, curated pick list in-app, so viewers don't need a friend or a competitor's email | Near-duplicate recommendations (BUG-1091) | UXR-02, UXR-04, UXR-10 |
| 3. Start on TV | Playback stalls, drops to the home screen, and the viewer switches apps | Stable playback, and autoplay that respects volume | Buffer drop-out (BUG-1042); autoplay volume (BUG-1077) | UXR-05, UXR-08 |
| 4. Switch device | Restarts the title or loses the list on the other device | Watchlist and resume position follow the viewer across mobile and TV | Watchlist sync (BUG-1058, Critical); resume sync (BUG-1061) | UXR-06, UXR-11 |
| 5. Finish or leave | Leaves unfinished, or sees finished titles still in Continue Watching | The title is finished, and Continue Watching shows only unfinished titles | Continue Watching timing (BUG-1121) | UXR-11, BUG-1121 |

**Competitive edge (status quo to future state):** Competitors win today where StreamLine leaves a gap: friends, a competitor's hand-picked emails, and another app after playback fails. The future state moves each of those workarounds inside the product, so the viewer has no reason to leave for them. [Only YouTube is evidenced (UXR-08). Netflix, Apple TV, and Prime Video are unverified. Confirm them with participants before claiming a competitive advantage over any of them.]

**Hypotheses to validate:** Fixing sync and playback keeps viewers who already started (Stage 3 and 4). Mood browsing and curated picks help viewers start (Stages 1 and 2). Both are assumptions until tested.

### Secondary evidence: Priya, 34 (heavy viewer, 14 years)

- **Role:** A long-time subscriber who watches heavily and wants something new to watch each night.
- **Goal:** Find a title she actually wants to watch, instead of scrolling until she gives up.
- **Friction:** "I open the app, scroll for like twenty minutes, and close it without watching anything. There's 15,000 titles but nothing I actually want. I ended up going back to a DVD." (UXR-01)
- **External workaround:** A DVD. It sits outside StreamLine, the same kind of exit as Tom's competitor emails.
- **Status:** She is a heavy viewer, not a Casual Browser, so she is evidence for the sync failure, not the persona. The notes don't say whether she still subscribes.

| Stage | Priya's current workaround | Future-state step | Evidence |
|---|---|---|---|
| 1. Curated start | Scrolls for twenty minutes, then closes the app | Short curated list for tonight | UXR-01, UXR-09 |
| 2. Save the pick | Has no reliable place to keep a title she finds | One list that follows her on every device | BUG-1058, UXR-06 |
| 3. Watch on the TV | Gives up mid-session when playback fails | Playback that doesn't drop out or blast trailers | BUG-1042, BUG-1077 |
| 4. Finish on any device | Loses her place when switching devices | Resume at the same spot | BUG-1061, UXR-11 |

_Persona evidence is one quote from one interview. Nothing in the bug data or focus group is specific to her._
