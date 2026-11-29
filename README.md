# QuietOps

A 60-second outage game that tests how alert layout affects diagnosis.

**Demo video:** https://youtu.be/QWo_SuQvVk4

**Play it:** https://quiet-ops-kohl.vercel.app

**Live results:** https://quiet-ops-kohl.vercel.app/results

## The problem

During a production outage, engineers can face dozens of alerts at once. Many come from services affected by the same failure. Sorting through those symptoms takes time while the outage continues.

## How the game works

1. Read the outage briefing.
2. Investigate the alerts before the 60-second timer runs out.
3. Pick the suspected root cause from four choices.
4. See the outcome and the actual root cause on the result screen.

## The experiment

We hypothesize that grouping related alerts and showing service dependencies helps more players identify the root cause within 60 seconds.

| Dashboard | What players see |
| --- | --- |
| Control | A chronological alert list |
| Grouped | Related alerts grouped by likely root cause, with a service dependency view |

- **Primary metric:** Correct diagnoses (`incident_resolved_correctly`).
- **Secondary metrics:** Time to a correct diagnosis in seconds and incorrect diagnoses (`incident_resolved_incorrectly`).
- **Guardrail:** Timeouts (`incident_timed_out`).

Only each player's first round counts. Replaying the same incident makes it easier to find the answer.

## How we use Flagsmith

| Flag | Purpose |
| --- | --- |
| `dashboard_variant` | Multivariate experiment flag that assigns each player to the chronological or grouped dashboard. |
| `quietops_enabled` | Kill switch that shows a maintenance screen when turned off. |
| `game_config` | Remote configuration for timer length and intro text that can change without a deploy. |

Flagsmith locks the experiment flag while an experiment is running, so the kill switch and game settings use separate flags. The game stores a randomly generated anonymous ID in the browser so returning players keep their assignment without signing in.

## Results

The [live results page](https://quiet-ops-kohl.vercel.app/results) checks for updates about once a minute and shows each dashboard's success rate, the estimated chance the grouped view performs better, and how players answered. A Vercel function in `api/results.js` reads Flagsmith results with a key kept on the server.

**Grouped is ahead.** Results from experiment #795 (50 players, as of Nov 29, 2026):

| Dashboard | Players | Found the root cause | Wrong diagnosis | Timed out |
| --- | --- | --- | --- | --- |
| Control (chronological list) | 23 | **39%** (9) | 52% (12) | 0% (0) |
| Grouped | 27 | **63%** (17) | 30% (8) | 4% (1) |

- Grouped players found the root cause **24 points more often** than list players (63% vs 39%), a 61% relative lift.
- Wrong diagnoses dropped from 52% to 30%.
- Estimated **chance that grouped is better: about 95%** (Beta-Binomial model on the found-the-root-cause rate).
- The guardrail held: one grouped player timed out (4%).

Before any results came in, we wrote down a decision rule: grouped wins at an 80% or higher chance of being better, with no more than 10 extra points of wrong calls, and at least 30 players per version. Grouped clears the 80% bar and the guardrail, but with 23 and 27 players it falls short of the 30-per-version minimum. By our own rule that makes the result strong early evidence, not a final verdict. The live results page applies the same rule.

### Next step: roll out the winner

The plan is to end the experiment and roll out grouped with the same `dashboard_variant` flag, in stages: **10% → 50% → 100%** of players. Each stage is a percentage change in Flagsmith, with no code change or deploy. If anything goes wrong at a stage, we turn the percentage back down. The live results page shows the current rollout stage once the experiment ends.

We stopped #595 early to redesign the grouped dashboard to resemble an on-call console and remove hints. We stopped #610 after one player to fix dependency lines that crossed service labels and make the map clickable. Only data from the current experiment, #795, counts. People who played an earlier version do not count again.

## Run it locally

Requires Node.js 20 or newer.

```sh
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:5173`. The game runs without a Flagsmith environment key. Those sessions do not contribute to the experiment.

## Tech stack

React, Vite, the Flagsmith JavaScript SDK, and Vercel.

## Team

- **Prabhjeev Sohi** built the game flow, dashboards, Flagsmith experiment integration, and live results page.
- **Michael Sugg** worked on the result screen, project documentation, and player recruiting.

## Built for

Toggle Wars: The Flagsmith Experimentation Hackathon (WeMakeDevs), Track 01: Test Something Real.
