# QA and polish pass, 2026-12-01 (branch `claude/dec-polish`)

Source-code and local-test state only. Nothing here was uploaded, playtested on Reddit, published or
entered on Devpost. r/Onefare still runs private version 0.0.3 (`fd75ea7`) until Franklyn uploads.

## Official rules, re-checked 2026-12-01

Sources: https://redditgameofday2026.devpost.com/ and https://redditgameofday2026.devpost.com/rules

- Submission period ends **Tuesday, December 8, 2026, 6:00 pm Pacific**.
- Judging December 9 (12:00 am PT) to December 16 (6:00 pm PT); winners on or around December 17, 3:00 pm PT.
- Stage one is pass/fail; stage two scores four **equally weighted** criteria: Delightful UX, Polish,
  Reddit-y, Daily Content.
- Prizes ($35,000): Best Daily Game $15,000 (1); Best Ported Daily Game $6,000 (1); Honorable Mentions
  $1,000 (10); Devvit Helper $500 (6); Feedback $200 (5).
- Required: app listing link, and a link to a public post running the game in a public subreddit with
  fewer than 200 members. Judges score from that post, so it must explain itself. A video, if given,
  should be under one minute (judges need not watch past 60 s). Public repo link is optional.
- The app does not need to be published; it must install and run consistently, free and unrestricted,
  until judging ends. No open-source licence is required.
- Bonus points named on the overview: Reddit features such as flair, comments, snoovatars, streaks.
  Discouraged: AI-looking UI, common concepts (trivia, space shooters), games "Reddit-y" only by being
  about Reddit.

## What ran

| Check | Result |
|---|---|
| `npm ci` (lockfile) | OK, 565 packages. Node 22.23.5 here vs `>=24` in `engines`: warning only |
| `npm run test:types` | Pass |
| `npm run lint` | Pass |
| `npm run test:unit` | 31/31 pass (30 before, +1 share-meter test) |
| `npm run build` | Pass. Shared client chunk 236 KB raw, 74 KB gzip; game.js 12 KB |
| Generator simulation, 400 days from 2026-11-15 | Deterministic every date; 0 ill-formed cities; no overlapping cells; worst generation 1.6 ms; greedy pay-per-fuel is optimal on 111/400 days, A-to-Z order on 1/400 |
| Browser render / screenshot | **Not run.** No browser or Playwright in this workspace. CI will publish `preview/claude/dec-polish` for a screenshot; that is still not a Reddit playtest |
| Reddit playtest | **Not run** (not allowed from here) |

## Scores against the criteria (1-10, judgement from code and past playtests)

| Criterion | Score | Evidence |
|---|---|---|
| Delightful UX | 7 | Playable in one tap from the feed; map plus chips with costs; cab drives the route; receipt with best-route toggle. Held back by a three-line first-run hint and no sound or haptics. |
| Polish | 7 | Server re-scores every shift; transactional saves tested against races; user actions gated to follow Devvit rules; CI on every push. Held back by no multi-player proof yet and no Journeys analytics. |
| Reddit-y | 6 | One stickied score thread, spoiler-tagged routes, feed card that shows your result, "argue your route" prompt. Judges will only get Copy result (Post my result and Join stay owner-only until Reddit review). No flair or snoovatars. |
| Daily Content | 8 | Deterministic city per date, weekday themes, automatic daily post, streaks, playable archive, next-city countdown. |

## Fixed on this branch

| SHA | Change |
|---|---|
| `cef9e84` | The stickied score comment told every player to tap Post my result, which only the owner sees before Reddit review. It now says Copy result and paste as a reply (applies to score threads created after the next upload). Copy toast points at the score thread. Archive receipts no longer say "first driver on the road today". |
| `dda1621` | Share text and posted comment now read like `One Fare #17 · Solid shift · $47 of $67 ▰▰▰▰▰▰▰▱▱▱ · 17/25 fuel · 3-day streak`. Route stays behind spoiler tags in the comment and is never in the copied line. |
| `b46bd14` | Phone fit: fare grid holds only fares, so Saturday's eight fit in two rows; Clear moves beside End shift, which shows the amount you would bank. When no other fare fits, the hint says so and End shift pulses. Offline hint. Chips press in, earnings and stop badges pop, fuel gauge eases (all off with reduced motion). Dimmed chips tell screen readers why. |
| `134f665` | Feed card on archive posts says "drivers have driven this city", not "today". |

No generator numbers changed; `known dates still generate the same city` still passes.

## Still open, most important first

1. These fixes are not live. r/Onefare runs 0.0.3 until a new version is uploaded and installed.
2. No verified play by three or more accounts on one day, so the crowd chart has never been seen on Reddit.
3. Devpost test link should point to one game post, not the subreddit (Devpost's own reminder).
4. Visual check of this branch on a phone: not done (no browser here).
5. PR #24 (`claude/submission-status`, docs only) is still open and unmerged; this branch does not touch
   `CLAUDE.md` or `docs/SUBMISSION.md`, so both can merge cleanly.
6. Possible later work, not attempted: shorter first-run hint or a one-time tap demo, streak flair,
   Devvit Journeys analytics (needs a new package), sound.

## Needs Franklyn

1. Review and merge `claude/dec-polish` (open the PR yourself or ask me to).
2. From the Codespace: `npm run dev` to playtest on r/aizoya_daily_dev on a phone, then, if happy,
   `devvit upload` and update the install on r/Onefare. This changes the live app, so only on your say-so.
3. Get two or three other accounts to play the same day; check **One Fare: drivers per day**.
4. Before December 8, 6:00 pm PT: swap the Devpost test link to one game post with scores in its
   thread, re-read the Devpost text (the share format and score-thread wording changed), and confirm
   r/Onefare is still under 200 members. Keep the app running through December 16.
