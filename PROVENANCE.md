# Provenance: Wyoming 2025 Regular Session

This repo is the archive of one finished legislative session: **Wyoming 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-14 to 2025-03-15). It holds only that session's folder:

    country:us/state:wy/sessions/2025/

| | |
|---|---|
| Bills | 556 |
| Files | 1,503 |
| Bills with roll-call votes | 391 |
| OpenStates' count when copied | 556 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/wy-legislation-scraper`](https://github.com/govbot-history/wy-legislation-scraper) |
| Source commit | [`5b11563b60e2ad202b735da11b2f89977661aea0`](https://github.com/govbot-history/wy-legislation-scraper/tree/5b11563b60e2ad202b735da11b2f89977661aea0) (2025-12-02T16:31:47+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/wy/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (311 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
