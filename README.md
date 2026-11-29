# Wyoming legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-14 to 2025-03-15.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, rebuilt from Govbot's raw scrape history (it was never in an older formatted repo), when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| The raw scrapes it was rebuilt from (its full history) | [govbot-history/wy-legislation-scraper](https://github.com/govbot-history/wy-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Layout
`country:us/state:wy/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.

## Known gaps
- Actions before 2025-11-26 carry 2025-11-26 as `first_seen`, not the date they happened: that is when Govbot's record of this session starts.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
