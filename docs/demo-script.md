# QuietOps demo video (~2.5 min)

Two parts, recorded separately and joined at 0:45. **Michael** records Part 1 (the problem and the
game). **Prabhjeev** records Part 2 (Flagsmith, results, rollout). Each person records their own
screen and voice, so nobody has to wait for the other.

Final numbers to quote (experiment #795, 50 players): **grouped 63% found the root cause vs 39% on the
list**, wrong calls 30% vs 52%, about **95% chance grouped is better**.

## Before recording (both)
- Open https://quiet-ops-kohl.vercel.app/?team=1 once in the browser you record with. Your rounds then
  don't count in the experiment.
- Screen at 1440×900 (or similar), browser zoom 110%, notifications off, quiet room.
- Record with any screen recorder (OBS, Screen Studio, Loom, Xbox Game Bar: Win+Alt+R). Export MP4.
- Keep each line short. It's fine to re-record a part; just keep the timing.

## Part 1: Michael (0:00–0:45)

Needs: the local dev server (`npm run dev`) so `?variant=control` and `?variant=grouped` work, or ask
Prabhjeev for a short screen share. On the live site you get whichever version Flagsmith gives you.

| Time | Show | Say |
|---|---|---|
| 0:00–0:15 | List view (`localhost:5173/?variant=control`). Scroll slowly through the alerts | "During an outage, on-call engineers get flooded: dozens of alerts at once, most of them side effects. Finding the one real cause is slow, and every minute down costs money." |
| 0:15–0:45 | Fresh start: intro pager → **Acknowledge** → list view → **Diagnose** → pick an answer → result screen (confetti if correct) | "QuietOps recreates that in 60 seconds. You're paged at 2 AM, alerts are firing, and you have to find the root cause before the timer runs out. But does the way alerts are shown change how fast people find it? We tested that." |

## Part 2: Prabhjeev (0:45–2:30)

Tabs open: `localhost:5173/?variant=grouped`, live `/results`, Flagsmith → Production →
`dashboard_variant`, `quietops_enabled`, experiment #795, Flagsmith → Development → `game_config`, and
`src/App.jsx` + `src/lib/flagsmith.js` in the editor.

| Time | Show | Say |
|---|---|---|
| 0:45–1:10 | Grouped view: click a service on the map, its alerts open. Then Flagsmith: `dashboard_variant`, 50/50 in experiment #795. Then code: the `variant === 'grouped'` line, `getExperimentFlag`, `trackEvent` | "Half the players get this instead: the same alerts grouped into one incident with a dependency map. Flagsmith decides who sees which version, records the exposure, and the game sends one event: found it, wrong call, or out of time." |
| 1:10–1:30 | Flagsmith: switch `quietops_enabled` **off on Production** → live site shows maintenance → switch it back **on** (under 30 s). Then change the timer in `game_config` on **Development**, reload localhost | "The experiment flag is locked while the test runs, so control lives in separate flags: a kill switch for emergencies, and remote config for the timer. We only change config in Development, so the live test stays fair." |
| 1:30–2:05 | `/results`: the numbers, the chance grouped is better, the outcome chart, then "The decision rule". Then the Flagsmith experiment page | "Grouped players found the root cause 63% of the time, against 39% on the list, with fewer wrong calls: about a 95% chance grouped is better. We wrote our decision rule before any results came in. Grouped clears the 80% bar, but we said 30 players per version, and we have 23 and 27, so our own rule calls this strong early evidence, not a final verdict." |
| 2:05–2:30 | Flagsmith: `dashboard_variant` and its variant weights (don't change them) | "The next step is to roll grouped out with this same flag: 10% of players, then 50%, then 100%, each one a percentage change with no deploy, and easy to turn back down. Flagsmith ran the test, and the same flag ships the winner." |

## Joining and submitting (Prabhjeev)
1. Join Part 1 + Part 2 (Clipchamp is built into Windows). Trim pauses, aim for 2:30, under 3:00.
2. Upload to YouTube as **Unlisted** (or Loom), check the link works in a private window.
3. Repo **public**, README merged, video link in the README and the submission.
4. Submit before **Sun Nov 29, 6:30 AM PT / 8 PM IST**. Late entries are not accepted.

## Michael's other jobs tonight
- Merge-free checks: play the live site once on your phone (after `?team=1`), make sure nothing is broken.
- Read the merged README and say if anything is confusing.
- Make sure you're registered on the hackathon page with your WeMakeDevs account (every team member must be).
- Star Flagsmith on GitHub (random AirPods draw).
