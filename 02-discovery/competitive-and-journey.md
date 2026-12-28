# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** Subscribers who watch on mobile and Smart TV and need to decide what to watch next. Evidence is from viewers in the interview set (UXR-01, UXR-12, UXR-06, UXR-11, UXR-08). _[Confirm persona name and segment (B2C, StreamLine Spotlight assumed from the research topic; not confirmed in `problem-hook.md`, which is still blank).]_

- **Goal, what is this user ultimately trying to achieve?:** Find something worth watching quickly, then watch it through to the end, on whichever device they are using.

- **Friction, the main barrier (moment of misery) stopping them:** Discovery breaks down. With roughly 15,000 titles, search only matches exact titles and recommendations feel repetitive, so users scroll for a long time and start nothing. When they do start, progress does not carry across devices and TV playback can drop to the home screen.

- **External tools the user is forced to use:**
  - **Another streaming app.** Participants switched to it after TV playback dropped to the home screen (BUG-1042).
  - **A competitor's hand-picked emails.** One lapsed subscriber cited these as the reason to keep watching elsewhere.
  - **Friends and word of mouth.** Several participants prefer human curation or recommendations from friends to in-product recommendations.
  - _[GAP: Competitor names and the specific features that pull users away are not in the research notes. Add them before this section can support a competitive comparison.]_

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
  - _[GAP: No verbatim quotes are in the synthesis. Add one direct quote from the interview notes so this line is evidence, not a summary. Do not paraphrase a quote from memory.]_

- **Journey map, a shareable link or the map file you committed:**

  | Stage | What the user does | Where it breaks | Evidence |
  |---|---|---|---|
  | 1. Browse | Scrolls the catalog, tries search | Search misses descriptive queries; choice overload | UXR-01, UXR-12, BUG-1080 |
  | 2. Choose | Relies on "Because you watched" rows, or asks friends and other apps | Repetitive recommendations; no mood-based browsing | BUG-1091, interview data |
  | 3. Start on TV | Presses play on Smart TV | Buffer stall returns to home screen; trailers blast at full volume | BUG-1042, BUG-1077, UXR-05, UXR-08 |
  | 4. Switch device | Picks up on mobile or another screen | Watchlist does not sync; resume resets to 0:00 | BUG-1058 (Critical), BUG-1061, UXR-06, UXR-11 |
  | 5. Finish or leave | Finishes the title, or leaves for another app | Unfinished titles; Continue Watching shows finished titles for up to 48 hours | BUG-1121 (Low) |

  _Map status: text draft only. Not yet a shareable link or a design file. The interview notes are not in the repo, so the stages above are built from the synthesis and the bug reports._
