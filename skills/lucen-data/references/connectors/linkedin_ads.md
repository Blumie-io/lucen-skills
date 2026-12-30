# LinkedIn Ads

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_linkedin_ads_performance` | campaign (or served pivot) / day | The pack's LinkedIn delivery fact |
| `gold_linkedin_ads_campaign_config_daily` | campaign or campaign group / day | Budget, bid, strategy and status that were in force that day. No delivery |

`list_tables` column descriptions name the exact pivot (campaign, creative,
etc.) this org's dataset uses.

## Additive / non-additive

Spend, impressions, clicks are additive within the served grain. If the
table exposes `reach`, treat it as non-additive across days and breakdowns.

## Ratios

The server lints `SUM`/`AVG` of stored ratios; the finding is a caveat,
not a block.

Recompute CTR/CPC/CPM from summed components. Do not AVG stored ratios.

## Do not join / do not sum

Do not add `gold_linkedin_ads_performance` to
`gold_linkedin_ads_campaign_config_daily`: one is delivery, the other is
settings. Do not invent a second grain by joining either to Meta or Google
tables unless the user asked for a combined view and you can align dates
and currency honestly.

## Campaign and campaign group settings by day

`gold_linkedin_ads_campaign_config_daily` has the settings that were in force,
not delivery.

- `fields_not_read` lists the columns this row did not read. An empty list means
  every watched field was read. NULL means the list was not recorded. `group` in
  the list means the campaign's group was not read. A 0 budget
  is a value, not "not read". An automatic `MAX_*` bid of 0 is NULL; a manual 0
  stays 0.
- `changed_fields` NULL is the first read of that entity. Empty `''` means it was
  compared with the previous read and nothing changed.
- `date` is the day a change was read, not the day it was made. The change happened
  between `previous_read_date` and `date`, also when they are consecutive days.
  `days_since_previous_read` is the length of that gap.
- Read `budget_lives_on` before adding budgets of campaigns and campaign groups.
  A group with no budget that is not `DYNAMIC` is `none`.
- Every column is a state, not a daily amount. Never add budgets across days,
  across a campaign group and its campaigns (both can have one),
  or of different currencies.

## Attribution

LinkedIn's served click attribution is whatever the dataset config pinned.
Do not assume Meta's 7d_click window.

## Typical questions → table

| Question | Table |
|---|---|
| Campaign spend / CTR | `gold_linkedin_ads_performance` |
| Budget, bid or status of a campaign or campaign group on a past day | `gold_linkedin_ads_campaign_config_daily` |
