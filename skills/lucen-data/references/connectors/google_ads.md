# Google Ads

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_google_ads_customer_performance` | account / day | Account totals |
| `gold_google_ads_campaign_performance` | campaign / day | Cross-channel campaign truth |
| `gold_google_ads_campaign_config_daily` | campaign / day | Status, budget, bidding strategy and bid target on each day, and the days they changed. No delivery |
| `gold_google_ads_campaign_settings_daily` | campaign or ad group / day | Budget, bid, strategy, target and status that were in force that day, in the columns shared with the other ad platforms. No change log |
| `gold_google_ads_campaign_device_performance` | campaign / device / day | Campaign delivery by device, including Performance Max |
| `gold_google_ads_campaign_network_performance` | campaign / network / day | Campaign delivery by network, including Performance Max |
| `gold_google_ads_ad_group_performance` | ad group / day | Conventional campaigns. Not Performance Max |
| `gold_google_ads_ad_performance` | ad / day | RSA / conventional ads |
| `gold_google_ads_asset_group_performance` | asset group / day | Performance Max packages |
| `gold_google_ads_device_performance` | account / device / day | Device mix (account grain) |
| `gold_google_ads_network_performance` | account / network / day | Search / YouTube / Discover mix |
| `gold_google_ads_geo_performance` | account / geo / day | Country / presence. Not campaign targeting |
| `gold_google_ads_age_performance` | ad group / age / day | Age diagnostics. Privacy-limited |
| `gold_google_ads_gender_performance` | ad group / gender / day | Gender diagnostics. Privacy-limited |
| `gold_google_ads_keyword_performance` | keyword / day | Search keyword diagnostics |
| `gold_google_ads_search_term_performance` | search term / day | Exposed queries. Partial |
| `gold_google_ads_pmax_search_term_performance` | campaign / search term / day | Exposed Performance Max queries. Partial |
| `gold_google_ads_conversion_action_performance` | conversion action / day | Conversion mix. No spend/clicks |

`brand_classification` on the keyword and search-term tables is `branded`,
`non_branded` or `unclassified`: whether the keyword text or search term
contains one of the brand terms set on the Search Console connection. With no
terms, and always for Performance Max, it is `unclassified`.

## Additive / non-additive

Customer and campaign facts are the totals sources. Device / network / geo
are additive **inside their own table** at account grain. Keyword and
search-term tables can be partial — never scale them to account totals. Age
and gender are independently partial.

## Ratios

The server lints `SUM`/`AVG` of these ratios and age × gender joins; the
finding is a caveat, not a block.

Recompute CTR/CPC/CPM from summed components. Do not add `conversions` and
`all_conversions` (alternative measures).

## Do not join / do not sum

**Do not join age × gender.** They are separate facts. Do not treat geo /
device / network as campaign totals. Do not add ad-group **or** asset-group
alone to reconstruct a mixed conventional + Performance Max campaign: sum
both. Conversion-action rows have no impressions, clicks, or spend.

## Bid targets and configuration history

`current_target_cpa` and `current_target_roas` in
`gold_google_ads_campaign_performance` are today's targets, repeated on every past
day. For the target or budget of a past day, use `target_cpa`, `target_roas` and
`campaign_budget_amount` in `gold_google_ads_campaign_config_daily`, joined on
`account_id`, `campaign_id` and `date`.

- NULL means no target. Never read it as 0.
- `target_source` = `manager_portfolio` with `target_cpa` NULL: there **is** a target,
  set by a manager account in its own currency. Say so; do not report "no target".
- A NULL `target_source` on old days can also mean that the target was not collected
  yet. If the campaign's first target appears on one same day for every campaign, that is
  the day collection started, not the day somebody set it.
- `change_count` = 0: Google's change log has nothing for that day. NULL: that day was
  not read to its end, so nothing can be said; never turn it into 0. Today is NULL until
  tomorrow's run unless something already changed.
- Changes on days before a campaign's first row are not counted: do not say that nothing
  changed those days.
- Google's log leaves out changes made with Google Ads Editor. To find every budget or
  target change, compare each day with the previous one; use `change_count` and the
  `*_changed_at` columns for the time of the change.
- `budget_changed_at`, `bidding_changed_at` and `status_changed_at` are the last change
  of that kind that day, in the account's time zone. Who made it is not stored.

## Campaign and ad group settings by day

Use `gold_google_ads_campaign_config_daily` when the question is a campaign and
Google's change log: counts, `*_changed_at`, and Google's own column names.
Use `gold_google_ads_campaign_settings_daily` when the question is the setting
that was in force, including ad groups, or a comparison with another platform
in `gold_metrics_campaign_config_daily`.

- `fields_not_read` lists the columns this row did not read. An empty list means
  every watched field was read. A 0 budget is a value, not "not read". Google sends 0
  for a bid or target that does not exist, so those are NULL, never 0.
- `target_kind` set with `target` NULL: there **is** a target, set by a manager account
  in a currency Lucen does not know. Say so; do not report "no target". A change of its
  amount is not in `changed_fields`.
- `changed_fields` NULL is the first read of that entity. Empty `''` means it was
  compared with the previous read and nothing changed. An account that only had
  manual strategies lists `target` as not read, so the day it first shows a
  target changes `strategy` and not `target`.
- `date` is the day a change was read, not the day it was made. The change happened
  between `previous_read_date` and `date`, also when they are consecutive days.
  `days_since_previous_read` is the length of that gap.
- Read `budget_lives_on` before adding budgets of campaigns and ad groups. An ad
  group budget is NULL: the budget lives on the campaign.
- Every column is a state, not a daily amount. Never add budgets across days,
  across a campaign and its ad groups, across campaigns that share one budget,
  or of different currencies. This table does not say
  which campaigns share a budget: `campaign_budget_id` in
  `gold_google_ads_campaign_config_daily` does.

## Attribution

Conversion-action rows carry the **current** attribution and counting
settings, not a historical window column. Do not invent click/view windows.

In conversion-action gold, `date` is the day of the attributed ad interaction
in the account reporting timezone. A Thursday purchase attributed to a Monday
click appears on Monday. Reporting by the day the conversion occurred requires
a native Google Ads report with `*_by_conversion_date` metrics.

## Typical questions → table

| Question | Table |
|---|---|
| Account spend / clicks | `gold_google_ads_customer_performance` |
| Campaign ranking | `gold_google_ads_campaign_performance` |
| Budget, target or status on a past day; when Google recorded a change | `gold_google_ads_campaign_config_daily` |
| Campaign or ad group setting that was in force, including ad groups | `gold_google_ads_campaign_settings_daily` |
| Performance Max creatives | `gold_google_ads_asset_group_performance` |
| Age or gender mix | the matching table; never both in one query |
