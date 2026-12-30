# TikTok Ads

## Tables and grain

Prefix `gold_tiktok_ads_`, suffix `_performance`, except the settings table.

| Table | Grain beyond account / day |
|---|---|
| `gold_tiktok_ads_account_performance` | none. Native daily reach / frequency |
| `gold_tiktok_ads_campaign_performance` | campaign |
| `gold_tiktok_ads_campaign_config_daily` | campaign or ad group. Settings in force that day, no delivery |
| `gold_tiktok_ads_ad_group_performance` | campaign + ad group |
| `gold_tiktok_ads_ad_performance` | campaign + ad group + ad |
| `gold_tiktok_ads_conversion_event_performance` | ad + event type. No spend |
| `gold_tiktok_ads_geo_performance` | country |
| `gold_tiktok_ads_age_performance` | age |
| `gold_tiktok_ads_gender_performance` | gender |
| `gold_tiktok_ads_device_performance` | device platform |
| `gold_tiktok_ads_placement_performance` | placement |

## Additive / non-additive

Spend, impressions, destination clicks are additive within one fact and one
currency. Account-day `reach` / `frequency` are **not additive over dates**.
Age and gender are independent; they are not a cube.

## Ratios

The server lints `SUM`/`AVG` of these ratios, reach, and age × gender joins;
the finding is a caveat, not a block.

Recompute CTR/CPC/CPM from summed components (decimal fractions). For
purchase ROAS: filter events to `website_purchase`, aggregate value and
spend separately, join once.

## Do not join / do not sum

Do not join age × gender × geo into an audience cube. Do not sum event types
into total conversions. Event facts have no spend or impressions.

## Attribution

Native attribution is TikTok `standard`. That is **not** a published
click/view window and not conversion-time.

## Campaign and ad group settings by day

`gold_tiktok_ads_campaign_config_daily` has the settings that were in force, not
delivery. TikTok's 0 budget, bid or target is no limit, so NULL.

- `fields_not_read` lists the columns this row did not read. An empty list means
  every watched field was read.
- `changed_fields` NULL is the first read of that entity. Empty `''` means it was
  compared with the previous read and nothing changed.
- `date` is the day a change was read, not the day it was made. The change happened
  between `previous_read_date` and `date`, also when they are consecutive days.
  `days_since_previous_read` is the length of that gap.
- Read `budget_lives_on` before adding budgets of campaigns and ad groups.
- Every column is a state, not a daily amount. Never add budgets across days,
  across a campaign and its ad groups,
  or of different currencies.

## Typical questions → table

| Question | Table |
|---|---|
| Account spend / reach | `gold_tiktok_ads_account_performance` |
| Campaign ranking | `gold_tiktok_ads_campaign_performance` |
| Budget, bid or status of a campaign or ad group on a past day | `gold_tiktok_ads_campaign_config_daily` |
| Website purchases | `gold_tiktok_ads_conversion_event_performance` filtered to `website_purchase` |
