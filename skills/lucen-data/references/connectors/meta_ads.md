# Meta Ads

Paid advertising across Facebook, Instagram and other Meta placements. Profile
follower balances use separate social reporting.

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_meta_ads_account_performance` | account / day | Account totals, daily trends, **authoritative reach / frequency / unique clicks** |
| `gold_meta_ads_campaign_performance` | account / campaign / day | Campaign delivery, spend, status, objective |
| `gold_meta_ads_campaign_config_daily` | account / campaign or ad set / day | Budget, bid, strategy, minimum ROAS and status that were in force that day. No delivery |
| `gold_meta_ads_adset_performance` | account / ad set / day | Ad set billing event and optimization goal |
| `gold_meta_ads_ad_performance` | account / ad / day | Ad / creative, video, CTA. Gallery grain |
| `gold_meta_ads_action_performance` | ad / day / action type / report time | Six fixed attribution views; conversion values and native purchase ROAS. Context spend repeats across action types |
| `gold_meta_ads_placement_performance` | ad / day / publisher / position | Placement delivery |
| `gold_meta_ads_demographic_performance` | account / day / age / gender | Audience mix. Row-level reach only |
| `gold_meta_ads_geo_performance` | account / day / country / region | Geo mix. Row-level reach only |
| `gold_meta_ads_device_performance` | ad / day / device | Device delivery |

## Additive / non-additive

Additive within one table: impressions, clicks, outbound clicks, spend.
`reach` and `frequency` are native at all nine daily delivery grains: account, campaign,
ad set, ad, placement, device, account demographics, campaign demographics and geographic. Both preserve Meta's
estimates for the exact row/day and remain NULL when omitted. SUM is not a valid
period frequency; averaging across dates, entities or breakdowns is only an
approximation and does not reproduce native deduplicated frequency for that scope.
A matching Meta report is required for period or combined-scope frequency.
Unique clicks remain available at account/demo/geo grains. Never synthesize period
reach by summing daily rows. Summing demo or geo reach does **not** reproduce account reach.

## Ratios

The server lints `SUM`/`AVG` of these ratios and of reach/frequency; the
finding is a caveat, not a block.

Recompute `SUM(clicks)/NULLIF(SUM(impressions),0)` (CTR),
`SUM(spend)/NULLIF(SUM(clicks),0)` (CPC),
`SUM(spend)*1000/NULLIF(SUM(impressions),0)` (CPM). Do not AVG `ctr`/`cpc`/`cpm`.

## Do not join / do not sum

Do not join or union gold facts to invent a wider delivery table. Do not sum
action types. Do not sum or average `cost_per_action_*` or native `purchase_roas_*`. Demo and geo stay at **account**
grain, not campaign totals.

## Attribution

`gold_meta_ads_action_performance` has one row per account/ad/day/action type/report time.
Select one action type and metric suffix: `1d_click`, `7d_click`, `28d_click`,
`1d_view`, `1d_ev`, or `meta_default`. Each has `action_count_`, `action_value_`,
`cost_per_action_`, and `purchase_roas_` columns.

`meta_default` is Meta's nested `value` with unified attribution requested and
its reported `attribution_setting` preserved. Do not reconstruct it by adding
windows or assume every ad has the same setting.

Native ROAS comes from `purchase_roas` for `omni_purchase` and
`website_purchase_roas` for `offsite_conversion.fb_pixel_purchase`. Other action
rows and omitted native values have NULL ROAS. Raw conversion values are in
`action_value_*`; do not sum overlapping aliases.

Period ROAS is calculated: aggregate one purchase type's value and divide by
COMPLETE spend from `gold_meta_ads_ad_performance` at matching account/ad/day,
including ad-days without purchase rows. Never use purchase-row spend alone or
average daily native ROAS. Keep currencies separate. Unavailable historical
metrics remain NULL; available counts/costs remain readable.

`instagram_profile_follow` counts ad-attributed Instagram follows on all nine
delivery tables; `instagram_profile_visits` counts ad-attributed visits on
ad/ad set/campaign/placement/device. These scalar outcomes have no per-window
variants. Delivery requests specify no attribution window or unified setting;
do not label these values 1d/7d or equate them with action `meta_default`.
They are not follower balances or net growth. Total Facebook Page
followers use `gold_facebook_page_day.followers` when enabled; other returned
follow/like actions keep their exact action types. Omitted fields stay NULL.
Reach and frequency are native daily metrics and remain nonadditive.

## Campaign and ad set settings by day

`gold_meta_ads_campaign_config_daily` has the settings that were in force, not
delivery. Amounts are in the account currency of that day.

- `fields_not_read` lists the columns this row did not read. An empty list means
  every watched field was read. NULL means the list was not recorded. Meta sends 0
  for a budget that does not exist, so that budget is NULL, never 0.
- `delivery_status` is what Meta reports as running, so an ad set that is on inside a
  paused campaign is `campaign_paused`. NULL on older days means it was not stored yet.
- `changed_fields` NULL is the first read of that entity. Empty `''` means it was
  compared with the previous read and nothing changed.
- `date` is the day a change was read, not the day it was made. The change happened
  between `previous_read_date` and `date`, also when they are consecutive days.
  `days_since_previous_read` is the length of that gap.
- Read `budget_lives_on` before adding budgets of campaigns and ad sets. The
  budget lives on one of those two levels, never on both.
- Every column is a state, not a daily amount. Never add budgets across days,
  across a campaign and its ad sets,
  or of different currencies.

## Typical questions → table

| Question | Table |
|---|---|
| How much did we spend this week? | Sum spend from `gold_meta_ads_account_performance` |
| Reach or frequency this week? | Daily values are available; native period reach/frequency require a matching Meta report |
| Which campaign spent most? | `gold_meta_ads_campaign_performance` |
| Budget, bid or status of a campaign or ad set on a past day | `gold_meta_ads_campaign_config_daily` |
| Which ads / creatives? | `gold_meta_ads_ad_performance` |
| Link clicks at 7-day click? | `gold_meta_ads_action_performance` |
| Reach by country? | Say native geo-row reach only; account reach is the account table |

## Campaign demographics (LUC-513)

`gold_meta_ads_campaign_demographic_performance` reports one row per account,
campaign, day, age and gender. Compare delivery and ad-attributed Instagram
profile visits/follows across demographic buckets. Use unbroken campaign gold
for campaign totals and existing demographic gold for account-level reporting.
These reports overlap: never sum them together or allocate unsegmented actions
to demographic buckets. Unknown provider labels remain unchanged; suppressed or
missing buckets are not inferred.

Instagram visits and follows retain provider-default delivery attribution (no
explicit window/unified setting). Unsupported/omitted values remain NULL.
Cost per visit/follow is spend divided by the corresponding count; zero/missing
counts yield NULL. Aggregate using matching sums, not averaged row costs; exclude
unavailable-result rows from both sums and disclose incomplete coverage. Reach,
frequency and unique metrics are non-additive across dates/campaigns.
