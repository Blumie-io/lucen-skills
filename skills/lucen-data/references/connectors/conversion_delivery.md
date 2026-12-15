# Conversion delivery (tracking and pixels)

Is the store's sales tracking reaching the ad platform? One row per day, client,
network and pixel or conversion action: the paid orders of the client's stores
next to the purchases the platform received. Written once a day by Lucen (not a
pipeline model); the last 30 days are rewritten every run because the
platform's recent numbers change. That run also deletes other pixels of the same
client and network inside the window, so a replaced pixel does not stay and
double-count orders. Rows older than the last run's window are what was
written then; do not add them to the current pixel. A client with no watched
pixel has no rows. NULL `paid_orders` means the count is unknown (no readable
store), not zero.

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_conversion_delivery_daily` | day / client (`brand_id`) / network / pixel or action (`source_id`) | Paid orders vs purchases received by Meta, server and browser, and Meta's match quality |

`day` is the local day in Buenos Aires. `received` is the larger of
`received_server` and `received_browser` (a purchase sent by both and
deduplicated by Meta counts once). `network` is `meta` today.

## Additive / non-additive

`paid_orders`, `received`, `received_server` and `received_browser` are additive
across days of one pixel. Do not add `received_server` and `received_browser`:
use `received`. Do not add rows of different pixels of one client without
asking: two pixels can see the same orders. `match_quality` (out of 10) is not
additive and is not per day: it is Meta's score when the row was written, the
same value on every row of one run. NULL means Meta did not give it.

## Ratios

Delivery rate = `SUM(received) / SUM(paid_orders)` over the period, from the
sums, never an average of daily rates. Compare only complete days: today is
not over. A day with fewer than 5 paid orders says little.

## Do not join / do not sum

- Do not join it to ad spend or platform conversions to "correct" them: it
  counts store orders and purchases received by the pixel, not attributed ads.
- Rows with NULL `paid_orders` or `received` are unknown, not zero.
- It holds totals only: no order, buyer or event.

## Attribution

None. Both sides count by the local day of the order or the event.

## Typical questions → table

| Question | Table |
|---|---|
| How many of my paid orders did Meta receive last week? | `gold_conversion_delivery_daily` (`SUM(received)`, `SUM(paid_orders)`) |
| Is my Meta pixel receiving my sales? | `gold_conversion_delivery_daily`, last complete days |
| Server or browser purchases for the pixel | `gold_conversion_delivery_daily` (`received_server`, `received_browser`) |
| Pixel match quality | `gold_conversion_delivery_daily` (`match_quality`, latest `updated_at`) |
