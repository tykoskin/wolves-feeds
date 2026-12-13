# West Shore Wolves game feeds

RSS and calendar (ICS) feeds for the West Shore Wolves. 12U and 10U games come from the public GameSheet schedule pages (Adray Community Hockey, season 15537). 12U also includes tournament seasons listed in `EXTRA_SEASONS` (Motown Snowdown, season 16989). 8U has no GameSheet feed; that schedule comes from the team's public SportsEngine calendar.

## Feeds
| Team | RSS | Calendar |
|---|---|---|
| 12U | https://tykoskin.github.io/wolves-feeds/wolves-12u.rss | https://tykoskin.github.io/wolves-feeds/wolves-12u.ics |
| 10U | https://tykoskin.github.io/wolves-feeds/wolves-10u.rss | https://tykoskin.github.io/wolves-feeds/wolves-10u.ics |
| 8U | https://tykoskin.github.io/wolves-feeds/wolves-8u.rss | https://tykoskin.github.io/wolves-feeds/wolves-8u.ics |
| All (12U and 10U games) | https://tykoskin.github.io/wolves-feeds/wolves.rss | https://tykoskin.github.io/wolves-feeds/wolves.ics |

Schedule page: https://events.westshorewolves.com/ (built by `site/build_site.py`; `/schedule/` redirects there).
Feed links page: https://events.westshorewolves.com/feeds/

The feeds are also reachable at https://events.westshorewolves.com/<file> (same file names). `docs/CNAME` holds the custom domain and is rewritten by the build; do not delete it.

## How it works
- `gamesheet_feed.py` (Python 3.9+, standard library only) downloads
  `https://gamesheetstats.com/seasons/<season>/teams/<team>/schedule`, reads the game data embedded in the page, and writes the feeds into `docs/`.
  The regular season is 15537. `EXTRA_SEASONS` adds more `(season id, Wolves team id)` pairs for a team. Those games go in that team's feed. A failed extra season is skipped. A failed regular season keeps the previous files for that team.
- 8U is downloaded from SportsEngine's public iCal
  (`https://ical.sportngin.com/v3/calendar/ical?team_ids=11f18a93-0d45-5b32-b4f0-7ec931f1172f`, the `webcal://` link over https). Events before the current season (August 1 through the next August 1) are dropped, including last season's January and February entries. A summary that says "time is TBD" is cleaned, and that event is marked all-day. The script writes `docs/wolves-8u.rss`, `docs/wolves-8u.ics`, and `docs/sportsengine-8u.json`.
- `site/build_site.py` puts those 8U events on the schedule page with the club Outlook calendar. An 8U-only Outlook row with the same day and title (practices, jamborees) is replaced by the SportsEngine row. An event Outlook lists for 8U and another team (Try Hockey, Picture Day, fundraisers) stays one club card. Outlook 8U rows that SportsEngine does not list are kept.
- Times are shown in America/Detroit. GameSheet calendar events use UTC start times and a 75 minute default length. 8U events use the SportsEngine end time.
- If a regular-season GameSheet page cannot be fetched, that team's old files are kept. A failed extra season is skipped and the rest of that team's feed is still written. If the SportsEngine calendar cannot be fetched, the previous 8U files are kept. The schedule page keeps the previous 8U events instead of dropping them. The script exits with an error only if every regular-season GameSheet fetch fails.
- `.github/workflows/update-feeds.yml` rebuilds the feeds and commits any changed files in `docs/`. It runs when `main` changes under `data/**`, `site/**`, `gamesheet_feed.py`, or the workflow file itself. The two-hour cron and the Actions "Run workflow" button remain as backups. GitHub often skips the cron.
- The workflow only commits `docs/`. That path is not a trigger, and a push made with `GITHUB_TOKEN` does not start another workflow, so a rebuild cannot loop. Overlapping runs share the `update-feeds` concurrency group and wait their turn (`cancel-in-progress: false`) so two runs do not push `docs/` at once.
- `data/heartbeat.json` is the file an external scheduler commits when the site is stale. See below.

## Setup
1. Create a public repo `tykoskin/wolves-feeds` and upload these files (including `.github/` and `docs/`).
2. Settings > Pages > Source: Deploy from a branch, Branch `main`, folder `/docs`.
3. Settings > Actions > General > Workflow permissions: Read and write.
4. Actions tab > Update feeds > Run workflow, to test.

## Changing teams or season
Edit `SEASON` and `TEAMS` at the top of `gamesheet_feed.py`. Team IDs are in the GameSheet stats URL (`/seasons/<season>/teams/<team>/...`).

Tournament games for a team already in `TEAMS` go in `EXTRA_SEASONS`: the team label mapped to a list of `(season id, that season's Wolves team id)`. The schedule page drops a club-calendar game when GameSheet has the same team within 3 hours, and keeps the GameSheet opponent, rink, and score.

## Rebuilding from outside GitHub
GitHub's scheduler is not reliable enough to keep the site fresh. An external job rebuilds by committing `data/heartbeat.json` on `main`.

The file is a JSON object with one field, `updated`, an ISO-8601 UTC timestamp with a `Z` suffix and no fractional seconds:

```json
{
  "updated": "2026-12-13T18:05:00Z"
}
```

Any new timestamp is enough. The workflow does not read the file. The push is the trigger.

The push has to be able to start workflows. A personal access token, a GitHub App token, or an SSH key does. The `GITHUB_TOKEN` from a workflow in this repo does not: GitHub will accept the commit and then skip the workflow.

```bash
python3 - << 'PY'
import json
from datetime import datetime, timezone
stamp = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
with open("data/heartbeat.json", "w", encoding="utf-8") as f:
    json.dump({"updated": stamp}, f, indent=2)
    f.write("\n")
PY
git add data/heartbeat.json
git commit -m "chore: rebuild heartbeat"
git push origin main
```

That push starts Update feeds. The run fetches GameSheet, SportsEngine, the club Outlook calendar, and the Badgers calendar, then commits `docs/` when the output changed. GitHub Pages publishes `docs/` from `main`.
