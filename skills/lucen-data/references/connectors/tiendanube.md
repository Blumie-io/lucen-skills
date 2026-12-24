# Tiendanube

## Tables and grain

Use these. They are kept current:

| Table | Grain | Use for |
|---|---|---|
| `gold_tiendanube_sales_by_day` | paid day / store / currency | Daily sales, net sales, orders and units, as the portal counts them |
| `gold_tiendanube_orders_current` | order | Every order in its latest state: status, amounts, discounts, UTM, `customer_ref` |
| `gold_tiendanube_order_items_current` | order line | Product and variant sales |
| `gold_tiendanube_variant_stock_daily` | day / store / variant | Stock, price and published status on each day |
| `gold_tiendanube_catalog_reads_daily` | day / store / dataset | Which lists were read on each day, and how many rows they had |

The first three start when the store's live sync started (or its backfill): check
`MIN(order_date)` or `MIN(paid_date)` before reporting an older period. Earlier days are
missing, not zero.

### Tables that are no longer updated

These hold data only up to the last time they were built, and a store connected later never
has them. Do not use them for a recent period or in a new query or dashboard. If one is the
only source for an older period, read `MAX(built_at)` first and say up to when it goes.

| Table | Grain | What to use |
|---|---|---|
| `gold_tiendanube_orders_daily` | placed day / store / currency | No longer updated. Use `gold_tiendanube_sales_by_day` (by paid day), or `gold_tiendanube_orders_current` grouped by `order_date` and `currency` |
| `gold_tiendanube_orders` | order | No longer updated. Use `gold_tiendanube_orders_current` |
| `gold_tiendanube_product_performance` | product, whole history | No longer updated. Use `gold_tiendanube_order_items_current` grouped by `product_id` and `currency`. Stock and price: `gold_tiendanube_variant_stock_daily`. The product image has no replacement |
| `gold_tiendanube_attribution_daily` | placed day / UTM | No longer updated. Use `gold_tiendanube_orders_current` grouped by `utm_source`, `utm_medium`, `utm_campaign` |
| `gold_tiendanube_coupon_performance` | coupon, whole history | No longer updated. The discount total is `discount_coupon_amount` on `gold_tiendanube_orders_current`. Sales per coupon only by id: `coupon_id` on `gold_tiendanube_orders_compat`. No current table has the coupon code |
| `gold_tiendanube_customer_ltv` | customer, whole history | No longer updated. Use `gold_tiendanube_orders_current` grouped by `customer_ref`, only since the live sync started. It is not a lifetime value for older customers |
| `gold_tiendanube_order_lifecycle` | order | No longer updated. Placed, paid and cancelled times are on `gold_tiendanube_orders_current`. Packed, shipped and delivered times have no replacement |
| `gold_tiendanube_funnel_daily` | day | No longer updated. No replacement. Say that checkout funnel data is not available for recent days |

To move an existing query, `gold_tiendanube_orders_compat` and
`gold_tiendanube_orders_daily_compat` are current and keep the column names of the first two.
Some of their columns are always NULL: check before you use one.

## Additive / non-additive

On `gold_tiendanube_sales_by_day` every amount and count is additive across days of one
`currency`. Never add across currencies. On the order and line tables sum `sale_amount`,
`net_sale_amount`, `sold_quantity` and `sold_amount`: they are already 0 for orders that do
not count as a sale.

`stock_qty` is a level: never `SUM` it across days, filter one `snapshot_date`. A store
with no rows on a day is not zero stock: with a `products` row in
`gold_tiendanube_catalog_reads_daily` it had no products (`rows_read = 0`), without one it
was not read that day.

Customer value is **per customer**: do not sum it to invent a store total without saying so.

## Days without sales

`gold_tiendanube_sales_by_day` has no row for a day on which no order was paid. For a daily
average, divide by the calendar days of the period, not by `COUNT(*)`, and say which one you
computed.

The old `gold_tiendanube_orders_daily` is dense instead: between the first and last order of
each `(store_id, currency)` pair, a day with no orders has every additive column at 0 and
`is_zero_filled` TRUE. There `COUNT(*)` counts calendar days and `AVG` includes the zero
days; filter `NOT is_zero_filled` for the days it sold. The days after its last build have
no row, and that does not mean zero sales.

## Ratios

The server lints `SUM`/`AVG` of stored rates; the finding is a caveat, not
a block.

Average order value is `SUM(sale_amount) / SUM(sale_orders)` on
`gold_tiendanube_sales_by_day`. Do not average a stored rate.

## Do not join / do not sum

Do not add daily totals to order-level rows. Do not add an old table to a current one: they
overlap in dates, and the old ones count by placed day while `gold_tiendanube_sales_by_day`
counts by paid day. The order lines already carry the order's dates and flags, so product
sales need no join.

## Attribution

The UTM columns of `gold_tiendanube_orders_current` are what the store received with the
order, NULL when none. They are not Meta or Google's click window.

## Typical questions → table

| Question | Table |
|---|---|
| Revenue this month | `gold_tiendanube_sales_by_day` |
| Best products | `gold_tiendanube_order_items_current` |
| Sales by UTM campaign | `gold_tiendanube_orders_current` |
| Total coupon discount | `gold_tiendanube_orders_current` (`discount_coupon_amount` where `counts_as_sale`) |
| Sales per coupon | `gold_tiendanube_orders_compat` by `coupon_id`; the code is not available |
| Checkout conversion or abandoned carts | Not available for recent days |
| Stock or price on a day | `gold_tiendanube_variant_stock_daily` |
