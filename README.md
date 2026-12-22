# Jaffle Games — analytics extracts

Nightly CSV extracts for Jaffle Games, a ~180-person studio shipping and
operating live-service games across an eight-title portfolio on six
storefronts (Steam, PlayStation, Xbox, Switch, iOS, Android). Revenue comes
from premium unit sales, in-app purchases, and season passes.

`data/` holds one CSV per source table; `data/README.md` is the data
dictionary. History runs 2025-08-01 to 2026-08-05.

Reports leadership keeps asking for:

- monthly active players and net revenue by title
- studio revenue by stream (premium, IAP, season pass) by month
- payer concentration (how much of IAP revenue the top players account for)
- retention by acquisition channel (organic vs paid social)
- release health: crash rate and engagement around each release

## dbt Charts

The Jaffle Games dbt Charts project is configured in the `pt1c-02co2` organization under the `jaffle-games-csv-pt1c-co2` project on dbtcharts.com. It reads the committed CSV extracts in `data/` directly, so no warehouse connection or credential is needed.

Boards:

- `charts/portfolio-pulse.yml` — monthly active players and net revenue by title, plus net revenue by stream.
- `charts/iap-concentration.yml` — IAP proceeds, title mix, and the top-decile payer share.
- `charts/growth-and-release-health.yml` — D1/D7 retention by acquisition channel and session health around releases.

Monthly portfolio results stop at July 2026. August is partial in the source extracts. Retention covers registration cohorts through July 28, 2026 so each cohort has a seven-day observation window. See each board's notes for metric definitions and limitations.
