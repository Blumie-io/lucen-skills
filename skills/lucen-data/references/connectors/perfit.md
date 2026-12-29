# Perfit / Marketing Nube

## Tables and grain

Prefix `gold_perfit_`.

| Table | Grain |
|---|---|
| `gold_perfit_campaign_performance` | one sent campaign (`account_id`, `campaign_id`) |
| `gold_perfit_campaigns_daily` | send day (`account_id`, `send_date`). A day with no send has no row |
| `gold_perfit_audience_growth_daily` | contact list + snapshot day (`account_id`, `list_id`, `snapshot_date`) |

An agency has one Perfit account per client in the same tables. `account_id` is the
account's name, the id `list_brands` shows for the client: filter or group by it, and never
join or count by `campaign_id` or `list_id` alone, because two accounts can repeat them.

`send_date` is the Buenos Aires day of the send. Opens and clicks count on the day the
campaign was sent, not the day they happened.

## Additive / non-additive

Counts (`emails_sent`, `delivered`, `bounces`, `unsubscribed`, `unique_opens`,
`unique_subscriber_clicks`, `clicks_total`, `conversions`) are additive across campaigns
and days. A person who opened two campaigns counts twice. `active_contacts` and
`total_contacts` are levels: never sum them over dates.

## Ratios

Recompute every rate from summed counts, never average a rate column: open rate =
`SUM(unique_opens) / SUM(delivered)`, click rate = `SUM(unique_subscriber_clicks) /
SUM(delivered)`, click-to-open = `SUM(unique_subscriber_clicks) / SUM(unique_opens)`.
Privacy proxies such as Apple Mail's can inflate opens; prefer clicks to compare
engagement.

## Do not join / do not sum

Do not sum contacts across lists: one contact can be in several. For the size today use the
latest `snapshot_date` of each list. `net_active_contacts_change` spans
`days_since_previous_snapshot` days. List history starts at the first sync.

## Attribution

`conversions` is Perfit's own count and is not reconciled with store orders. The amount
sold is not loaded: say so instead of estimating it.

## Typical questions → table

| Question | Table |
|---|---|
| Which campaigns performed best | `gold_perfit_campaign_performance` |
| Sends, opens and clicks by day, week or client account | `gold_perfit_campaigns_daily` |
| Are the lists growing | `gold_perfit_audience_growth_daily` |
