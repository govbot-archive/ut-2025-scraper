# Utah legislature: 2025 General Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-12-06 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/ut-2025`](https://github.com/govbot-archive/ut-2025)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/ut-2025/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [47572729183](https://github.com/govbot-archive/ut-2025-scraper/actions/runs/47572729183), 2026-12-06, on Govbot's home runner (Ida): OpenStates' `ut` scraper, `bills`. Its output is commit [`087b3bfd`](https://github.com/govbot-archive/ut-2025-scraper/tree/087b3bfd23f4c97420fc11b3b57b821abfe47be3); nothing was scraped after it.
- It was `govbot-openstates-scrapers/ut-2025-scraper` until 2026-12-06, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/ut/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
