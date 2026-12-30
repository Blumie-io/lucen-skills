# Metrics

Cross-source daily facts built from the ad and store gold tables above. One
run per day, after that day's source syncs finish.

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_metrics_account_daily` | source / account / day / currency | Spend, delivery and store revenue per account |
| `gold_metrics_campaign_daily` | source / account / campaign / day / currency | Campaign spend and delivery across ad platforms |
| `gold_metrics_ad_group_daily` | source / account / campaign / ad group / day / currency | Ad group (Meta ad set) spend and delivery |
| `gold_metrics_ad_daily` | source / account / campaign / ad group / ad / day / currency | Ad spend and delivery |
| `gold_metrics_brand_search_daily` | day / ad account or property / currency | Paid brand search (Google Ads) next to organic brand search (Search Console) |
| `gold_metrics_campaign_config_daily` | platform / account / level / entity / day | Budget, bid, strategy, target and status that were in force that day, across ad platforms. No delivery |

`source` is the connector id: `meta_marketing`, `google_ads`,
`tiktok_marketing`, `linkedin_ads`, `shopify`, `tiendanube`. LinkedIn has no
ad group or ad rows. Shopify and Tienda Nube have account rows only (the
shop or store).

## Additive / non-additive

Every measure (`impressions`, `clicks`, `spend`, `conversions`,
`conversion_value`) is additive across days, accounts and campaigns of the
same source **and the same currency**. `currency` is part of the grain: never
SUM `spend` across currencies. Group by `currency` or filter to one.

A NULL measure means that source does not report it (TikTok and LinkedIn have
no `conversion_value`; Meta is NULL on days or accounts without action data). It is not zero: do not COALESCE it to 0 before an
average or a ratio.

## Ratios

No ratio is stored. Compute it after the sum, from the summed parts, and keep
the source:

- CTR = `SUM(clicks) / SUM(impressions)`
- CPC = `SUM(spend) / SUM(clicks)`
- CPA = `SUM(spend) / SUM(conversions)`
- ROAS = `SUM(conversion_value) / SUM(spend)`

Never AVG a daily ratio: a month of CTR is the month's clicks over the
month's impressions.

## Do not join / do not sum

- `conversions` and `conversion_value` mean different things per source:
  Google Ads conversions, Meta purchases (`omni_purchase`, 7-day click window), TikTok optimization events, LinkedIn website
  conversions, store gross revenue for Shopify and Tienda Nube. Do not add
  them across sources.
- Store revenue (`shopify`, `tiendanube`) and ad platform conversions describe
  the same sales from two sides. Adding them double counts. ROAS from the
  store and ROAS from Meta are two numbers; report both, labelled.
- Do not add a finer grain to a coarser one: account rows already include
  their campaigns.

## Paid vs organic brand search

`gold_metrics_brand_search_daily` has `source` = `google_ads` rows (`account_id`
is the ad account, `paid_*` columns) and `search_console` rows (`account_id` is the
site URL, `organic_*` columns, web search). For one client, filter `account_id` to
its ad accounts and sites. Branded means the search term contains one of the brand
terms set on the Search Console connection.

- Report `paid_unclassified_spend_share` with any paid brand number, computed as
  `SUM(paid_unclassified_spend) / SUM(paid_spend)`. It holds Performance Max,
  Display, video, search terms Google does not disclose and accounts without
  brand terms, so it is rarely zero.
- NULL branded columns mean that nothing could be classified (no brand terms),
  not that there was no brand traffic.
- `search_console` rows have no `currency`. To compare the two sides, sum each
  `source` by date; group paid money by `currency`.
- Search Console data arrives about three days late: leave the last days out of
  a paid vs organic comparison. The two sides also use different time zones.
- Two numbers moving together is not proof that one caused the other.

## Campaign settings across platforms

`gold_metrics_campaign_config_daily` is a view over each pack's campaign-settings
table. Use a pack table when the question is about that platform only. Google's
pack table is `gold_google_ads_campaign_settings_daily`, not
`gold_google_ads_campaign_config_daily`.

This view has no `source` column. Filter by `platform`: `google_ads`, `meta_ads`,
`tiktok_ads`, `linkedin_ads` or `mercadolibre_ads`.

- `fields_not_read` lists the columns this row did not read. An empty list means
  every watched field was read. NULL means the list was not recorded. A 0 is a
  value, not "not read", except where that platform treats 0 as none.
- `changed_fields` NULL is the first read of that entity. Empty `''` means it was
  compared with the previous read and nothing changed.
- `date` is the day a change was read, not the day it was made. The change happened
  between `previous_read_date` and `date`, also when they are consecutive days.
  `days_since_previous_read` is the length of that gap.
- Read `budget_lives_on` before adding budgets of campaigns and their children.
- Every column is a state, not a daily amount. Never add budgets across days,
  across a campaign and its children, across campaigns that share one budget,
  or of different currencies. Amounts are in `currency`.

## Attribution

Each source keeps its own attribution and date convention, copied from its
gold table: ad platforms report by delivery date in the ad account's
timezone, stores by order date in the store's timezone. The metrics tables do
not re-attribute anything.

When a source's sync fails on a day, its rows are left as they were from the
last good run, not set to zero. A recent day can therefore be missing or
stale for one source while the others are current.

## Typical questions → table

| Question | Table |
|---|---|
| Spend by platform this month, per currency | `gold_metrics_account_daily` |
| Brand spend on Google Ads against organic brand clicks | `gold_metrics_brand_search_daily` |
| Which campaigns spent the most across Meta and Google | `gold_metrics_campaign_daily` |
| Budget or status of a campaign across ad platforms on a past day | `gold_metrics_campaign_config_daily` |
| Monthly CTR of an ad account | `gold_metrics_account_daily` (sum, then divide) |
| Store revenue next to ad spend | `gold_metrics_account_daily`, `shopify` / `tiendanube` rows apart from ad rows |
