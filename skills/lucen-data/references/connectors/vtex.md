# VTEX

## Tables and grain

Use these. They are kept current:

| Table | Grain | Use for |
|---|---|---|
| `gold_vtex_sales_by_day` | paid day / store / currency | Daily sales, net sales, orders and units, as the portal counts them |
| `gold_vtex_orders_current` | order | Every order in its latest state |
| `gold_vtex_order_items_current` | order line | Product and SKU sales |
| `gold_vtex_orders_compat` | order (`account_name`, `order_id`) | The columns of the old `gold_vtex_orders`, raw VTEX statuses included. This is the only table whose `status` can be `unpaid` |
| `gold_vtex_sku_stock_daily` | day / store / SKU | Availability, price and stock of every SKU on each day |
| `gold_vtex_catalog_reads_daily` | day / store / dataset | What was read of the store on each day, and what was not |

The order tables start when the store's live sync started (or its backfill): check
the oldest day of the table (`order_date`, or `order_created_date` in the compat one) before
reporting an older period. The catalog tables start on the
first day the catalog was read. Earlier days are missing, not zero.

### Tables that are no longer updated

| Table | Grain | What to use |
|---|---|---|
| `gold_vtex_orders` | order (`account_name`, `order_id`) | No longer updated. Use `gold_vtex_orders_compat`, which has the same columns (some are always NULL there: check before you use one). If the old table is the only source for an older period, read `MAX(fetched_at)` first and say up to when it goes |

## Stock and availability

`gold_vtex_sku_stock_daily` has two facts that come from different places. Never swap them:

- `is_available`: whether the store sold the SKU that day. Use it to count SKUs out of stock,
  or the days a SKU could not be bought. NULL means "not read" (the store's search was closed),
  not "available": leave that day out of the count and say so. `COUNTIF(NOT is_available)` on
  such a day gives 0, which is not zero stock-outs.
- `available_qty`: the exact units left. VTEX gives it one SKU at a time, so in a large
  catalog only a part is read each day. `is_stock_read = FALSE` means it was not read, and the
  quantity is NULL: never treat it as 0, and say how many SKUs were read
  (`COUNTIF(is_stock_read)` of the day's rows). `stock_read_at` is when.

`is_on_sale = FALSE` does not say why: sold out, inactive and hidden look the same.
A SKU that leaves the search when it sells out has no name, brand or category on that day:
take the last known ones of the same `account_name` and `sku_id` from an earlier day.
`search_quantity_band` comes in steps (0, 1, 10, 100, 99999) and is not a number of units.
`has_unlimited_stock` SKUs have no quantity. Prices are those of the store's default sales
channel (`sales_channel`), automatic promotions included.

## Additive / non-additive

`order_value`, `total_units`, and `items_selling_amount` sum across orders only when every row shares the same `currency_code`. Do not sum orders across accounts without filtering to one `account_name`.

Stock is a level: never `SUM` `available_qty` across days, filter one `snapshot_date`. A store
with no rows on a day is not zero stock: check `is_read` in `gold_vtex_catalog_reads_daily`.

## Ratios

Recompute any rate from summed parts (for example average order value = `SUM(order_value) / COUNT(*)`) instead of averaging stored totals.

## Do not join / do not sum

`gold_vtex_orders_compat` holds one row per order in its latest state, with aggregated item counts and amounts: do not join it to itself on different dates. Lines are in `gold_vtex_order_items_current`. Do not add `gold_vtex_orders` to it: they overlap.

## Attribution

VTEX OMS data is store order facts, not ad-platform attribution. `origin` and `sales_channel` are the store's own classification, not Meta or Google click windows.

`utm_source`, `utm_medium` and `utm_campaign` are the last-touch UTMs the store recorded on each order (VTEX `marketingData`). Blank values are NULL. Use them to split store sales by platform and by paid vs organic; they will not match the conversions an ad platform reports, which use its own click and view windows.

Platform from `utm_source` (case-insensitive):

| `utm_source` | Platform |
|---|---|
| `google` | Google |
| `fb`, `ig`, `meta`, `facebook`, `instagram` | Meta |
| `tiktok` | TikTok |
| NULL | No UTM (direct, organic search or untagged) |

Paid vs organic. Compare `utm_source` and `utm_medium` case-insensitively (`LOWER(...)`). Apply the rules in this order; the first match wins:

1. Organic social: a Meta source and `utm_medium` is `social` and `utm_campaign IS NULL`.
2. Paid: `utm_medium` is `cpc` or `paid`, or contains `pauta` (a store's own paid tag, for example `pautacybermonday26`), or a Meta placement (`instagram_feed`, `instagram_stories`, `facebook_mobile_feed`, ...), or a Meta source with `utm_campaign IS NOT NULL`.
3. Anything else: report the raw `utm_source` / `utm_medium` / `utm_campaign` and do not invent a channel.

`utm_campaign` is whatever the store recorded: a Meta campaign id, a Google campaign name or free text. Do not assume it joins to ad-platform campaign ids.

Exclude cancelled orders (`status = 'canceled'`) when counting sales, as for any store revenue.

`unpaid` is a status only on `gold_vtex_orders_compat`. The old `gold_vtex_orders` keeps the raw VTEX status and never has `unpaid`. What `unpaid` means is the rule in `normalize_vtex`. `payment-pending` is also not a sale. `status NOT IN ('canceled', 'unpaid')` still counts orders that are awaiting payment.

A paid order can have `order_is_complete = FALSE` and an authorization, and then keeps a status such as `handling`. Neither `gold_vtex_orders` nor `gold_vtex_orders_compat` exposes an authorization or paid column, so a row cannot be filtered safely from `order_is_complete` alone. Rows keep their old status until they are read again. The portal's E-commerce pages leave unpaid orders out because they read `paid_at`.

## Freshness

Orders are real time. The catalog is read once a day: the last day of `gold_vtex_catalog_reads_daily` with `is_read` says how recent it is.

## Typical questions → table

| Question | Table |
|---|---|
| Revenue by day | `gold_vtex_sales_by_day` |
| Order status mix | `gold_vtex_orders_compat` |
| Units sold by product or SKU | `gold_vtex_order_items_current` |
| Store sales by platform (UTM) | `gold_vtex_orders_compat` (group by mapped `utm_source`) |
| Paid vs organic store sales | `gold_vtex_orders_compat` (`utm_medium`, `utm_campaign`, rules above) |
| Which SKUs cannot be bought, since when | `gold_vtex_sku_stock_daily` (`is_available`) |
| Units left of a SKU | `gold_vtex_sku_stock_daily` (`available_qty` where `is_stock_read`) |
| Price of a SKU over time | `gold_vtex_sku_stock_daily` (`price_amount`) |
