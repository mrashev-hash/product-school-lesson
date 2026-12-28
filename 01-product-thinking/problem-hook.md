# Problem Hook & Value Proposition: StreamLine Spotlight

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 2 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

## 1. Chosen scenario

**Path:** StreamLine Spotlight (B2C)

Chosen because the research covers existing subscribers on mobile and Smart TV, and the sync failure is the sharpest defect in the evidence.

## 2. The strategic crisis

_The 20% projected subscription revenue loss is an assumption based on figures provided by Finance. It is not in the research notes or `ai-synthesis.md`._

> If we do nothing for 12 months, the company will lose a projected 20% of subscription revenue as loyal viewers leave for competitors.

## 3. The moment of misery

> The user is currently forced to restart titles on another device, because the watchlist does not sync between mobile and TV and resume resets to 0:00 on any other device, so titles never get finished (UXR-06, UXR-11, BUG-1058 [Critical], BUG-1061). Some users have switched to another app after playback drops to the home screen (UXR-08, BUG-1042).

## 4. Problem hook

> We must protect a projected 20% of subscription revenue by fixing the cross-device sync failure that drops loyal viewers' watchlists and resume positions between mobile and TV, because competitor trials are about to give them a reason to leave.

## 5. Value proposition

> For **loyal StreamLine subscribers who watch on mobile and Smart TV**, we will **keep their watchlists and resume positions in sync across every device so they finish what they start** because **competitor trials are about to give them a reason to leave**.

## 6. Cold-read self-review

_To be answered by you. The gaps below are the ones I'd check first._

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes, conditionally. The 20% loss is a Finance figure that is based on high-level estimates. Finance needs to run a full forecast to confirm the full impact. |
| Is the moment of misery systemic, or just an edge case? | Systemic in ticket volume, thinner in interviews. BUG-1058 is Critical with 340+ tickets this quarter. The interview evidence rests on the two cited IDs (UXR-06, UXR-11) in a sample of 11. |
| Does the value proposition actually remove the obstacle? | Partly. Cross-device sync and resume fixes remove the restart-on-another-device pain. They don't fix TV playback dropping to the home screen (BUG-1042), which is also why some users switched apps. Either narrow the claim to sync and resume, or name playback as a separate fix. |

## 7. Finalized hypothesis _(complete in Module 3)_

> Based on 11 viewer interviews, one focus group (6 participants), 10 bug reports, and segment data showing Casual Browsers churn 14 points less when Spotlight-exposed, I believe that **keeping watchlists and resume positions in sync across mobile and Smart TV** for **Casual Browsers** will result in **more started titles being finished**, as measured by a **[X%] increase in cross-device completion rate** (titles started on one device and finished within 14 days). I will protect **Smart TV buffer drop-out rate** and **Casual Browser cancellation rate** and will make a go/no-go decision after **eight weeks post-launch, against a matched non-exposed baseline**.
>
> _Full hypothesis and metrics: `03-analytics/hypothesis-and-metrics.md`. The [X%] placeholder awaits a completion baseline._

## Link to full artifact

_[link to your Problem Hook Builder export]_
