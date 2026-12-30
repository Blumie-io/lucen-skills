# MercadoLibre

## Tables and grain

Use these. They are kept current:

| Table | Grain | Use for |
|---|---|---|
| `gold_mercadolibre_sales_by_day` | paid day / seller / currency | Daily sales, net sales, orders, units, Mercado Libre fees and seller shipping, as the portal counts them |
| `gold_mercadolibre_orders_current` | order | Every order in its latest state: status, amounts, fees, returns, shipment |
| `gold_mercadolibre_order_items_current` | order line | Product and variation sales |
| `gold_mercadolibre_item_stock_daily` | day / seller / listing / variation | Stock, status, pause reason and listed price on each day |
| `gold_mercadolibre_items` | listing | Every listing in its latest state: title, picture, link |
| `gold_mercadolibre_seller_reputation_daily` | day / seller | Reputation color, claims, late dispatch and cancellation rates |
| `gold_mercadolibre_catalog_reads_daily` | day / seller / dataset | Which lists were read on each day, and how many rows they had |
| `gold_mercadolibre_orders_status_daily_compat` | placed day / product / status | Orders, units and gross by status, cancelled and unpaid included |
| `gold_mercadolibre_orders_status_by_region_daily_compat` | placed day / status / cancellation category | Cancelled orders by reason. It has no province |
| `gold_mercadolibre_order_geography_compat` | order | Shipment id, logistics type (Flex) and delivery province and city; see "Shipments, Flex and delivery zone" |
| `gold_mercadolibre_ads_campaign_performance` | campaign / day | Product Ads campaigns |
| `gold_mercadolibre_ads_campaign_config_daily` | campaign / day | Daily budget, strategy, ROAS or ACOS target and status that were in force that day. No bid and no lifetime budget |
| `gold_mercadolibre_ads_ad_group_performance` | ad group / day | Ad group delivery |
| `gold_mercadolibre_ads_ad_group_items` | ad group / item | Items in an ad group |

**Which connection brings what.** Orders, sales, stock and reputation need the MercadoLibre
Commerce connection. A seller connected only through MercadoLibre Ads has the
`gold_mercadolibre_ads_*` tables and nothing else: that is missing data, not zero sales. Tell
the user to connect MercadoLibre Commerce. When it is connected, Lucen loads past orders as
far back as the org's plan goes (90 days on Free, 6 months on Pro, 12 months from Team up),
and then each order as it happens. A connection made under another plan keeps the history
loaded then.

The order tables start when the seller's live sync started (or its backfill): check
`MIN(order_date)` or `MIN(paid_date)` before reporting an older period. Earlier days are
missing, not zero. The daily catalog tables start on the first day the catalog was read, and
no older day can be recovered.

### Tables that are no longer updated

These hold data only up to the last time they were built, and a seller connected later never
has them. Do not use them for a recent period or in a new query or dashboard. If one is the
only source for an older period, read `MAX(updated_at)` first and say up to when it goes.

| Table | Grain | What to use |
|---|---|---|
| `gold_mercadolibre_sales_daily` | placed day / product / status | No longer updated. Use `gold_mercadolibre_sales_by_day` (by paid day), and `gold_mercadolibre_order_items_current` grouped by `product_id` and `currency` for products. The net after Mercado Pago taxes and billing has no replacement |
| `gold_mercadolibre_sales_by_region_daily` | placed day / province | No longer updated. Join `gold_mercadolibre_orders_current` to `gold_mercadolibre_order_geography_compat` on `seller_id` and `order_id`, and group by `province_name` |
| `gold_mercadolibre_orders_status_daily` | placed day / product / status | No longer updated. Use `gold_mercadolibre_orders_status_daily_compat`, same columns |
| `gold_mercadolibre_orders_status_by_region_daily` | placed day / province / status | No longer updated. Use `gold_mercadolibre_orders_status_by_region_daily_compat` for the cancellation category. For provinces join as in the regional sales row |
| `gold_mercadolibre_cancellations` | placed day / product / reason | No longer updated. By product, use `gold_mercadolibre_orders_status_daily_compat` with `order_status = 'cancelled'`. By reason, use `cancellation_category` on the by-region view. The reason of each product has no replacement |
| `gold_mercadolibre_order_geography` | order | No longer updated. Use `gold_mercadolibre_order_geography_compat`. Province code and postal code have no replacement |
| `gold_mercadolibre_pack_split_lineage` | cancelled order / shipment | No longer updated. No replacement |
| `gold_mercadolibre_financial_events_daily` | movement day / category | No longer updated. No replacement. An engineering audit: never add its amounts to sales |

## Additive / non-additive

On `gold_mercadolibre_sales_by_day` every amount and count is additive across days of one
`currency`. Never add across currencies. On the order and line tables sum `sale_amount`,
`net_sale_amount`, `sold_quantity` and `sold_amount`: they are already 0 for orders that do
not count as a sale.

`net_sale_amount` is sales minus returns. It is **not** what the seller receives: fees and
shipping are separate columns (`marketplace_fee_amount`, `seller_shipping_cost_amount`), and
Mercado Pago taxes and billing are in no current table. Say so when asked for the net the
seller was paid. `seller_shipping_cost_amount` is NULL when unknown: that is not zero.

Order counts on the status tables are per product: do not add them across products.

`gold_mercadolibre_sales_by_day` has no row for a day on which no order was paid. For a daily
average, divide by the calendar days of the period, not by `COUNT(*)`.

## Stock and listings by day

`available_qty` is a level: never `SUM` it across days, filter one `snapshot_date`.

- **Count stock once per `stock_key` and `is_full`.** Several listings can sell the same product
  and then show the same stock. Take one row per `seller_id`, `stock_key` and `is_full` before
  you add units up: what is in Mercado Libre's warehouse and what the seller keeps are two stocks.
- **Full.** When `is_full`, `available_qty` is only the stock in Mercado Libre's warehouse.
  Units the seller keeps elsewhere are not in it, so `is_out_of_stock` there does not mean
  that the seller has none left. Say it when you report the stock of a Full listing.
- **Paused listings.** `status_reason` says why, with one reason or several in one text
  (`out_of_stock,paused_by_seller`): filter with `LIKE '%out_of_stock%'`, never with `=`.
  Mercado Libre gives no reason for some of them: report those as unknown.
- **Unchanged, gone or not read.** An unchanged listing has the same row on both days. A
  listing missing from a day that was read had left the catalog. When the seller has no
  `items` row in `gold_mercadolibre_catalog_reads_daily` for a day, it was not read that day
  and nothing can be said about it; `rows_read = 0` is a seller with no listings.
- **`status = 'unreadable'`.** The listing exists, but Mercado Libre did not let Lucen read it
  that day: its stock, price and real status are unknown. It is not closed or out of stock.
  Everything else on the row is NULL, `is_full` and `stock_key` included, and `variation_id` is
  empty even if the listing has variations, so by variation it would look as if they had been
  removed. To compare two days, leave out every `item_id` that is `'unreadable'` on either one,
  and compare by `item_id` before `variation_id`.
- **`items_api_price_amount` is not the selling price.** It is the price before campaign
  discounts, and it was higher than the price the buyer paid on about half of the active
  listings tested. `items_api_original_price_amount` does not show those discounts either. For
  the price of what was sold use `unit_price` on `gold_mercadolibre_order_items_current`. The
  current price with its discount is not available.

Example, units in stock on the last day read:

```sql
SELECT seller_id, SUM(available_qty) AS units
FROM (
  SELECT seller_id, available_qty
  FROM `{client}_gold.gold_mercadolibre_item_stock_daily`
  JOIN (
    SELECT seller_id, MAX(snapshot_date) AS snapshot_date
    FROM `{client}_gold.gold_mercadolibre_catalog_reads_daily`
    WHERE dataset = 'items'
    GROUP BY seller_id
  ) USING (seller_id, snapshot_date)
  WHERE status IN ('active', 'paused')
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY seller_id, stock_key, is_full ORDER BY item_id, variation_id
  ) = 1
)
GROUP BY seller_id
```

Reputation rates and counts cover the period named in their `_period` column (60 days, for
example), not the day. Compare days, never add or average them.

## Ratios

The server lints `SUM`/`AVG` of ACOS / ROAS; the finding is a caveat, not
a block.

Recompute ACOS / ROAS from SUM(ads spend) and SUM(sales) at a compatible
grain. Do not average those ratios. Average order value is
`SUM(sale_amount) / SUM(sale_orders)` on `gold_mercadolibre_sales_by_day`.

## Do not join / do not sum

Do not add daily totals to order-level rows. Do not add an old table to a current one: they
overlap in dates, and the old ones count by placed day while
`gold_mercadolibre_sales_by_day` counts by paid day. Their net is a different measure too. The
order lines already carry the order's dates and flags, so product sales need no join.

To add the picture to product sales, left join `gold_mercadolibre_items` on `seller_id` and
`item_id = product_id`, and keep the sales without a match. The table has only listings seen
in the daily read of the seller's catalog. A product sold from a listing that had already left
it has no picture there: its title is `title` on the order line.

Ads facts do not replace sales facts.

## Shipments, Flex and delivery zone

Use `gold_mercadolibre_order_geography_compat` (one row per order) for shipment counts and
delivery zones. Flex is `logistic_type = 'self_service'`; other values (`xd_drop_off`,
`cross_docking`, `drop_off`, `fulfillment`, `default`) are other logistics. The delivery zone
is `province_name` (and `city_name` for a finer cut): the names of the delivery destination,
never the buyer's residence, and never a street, number, postal code or coordinates.

- **Count shipments, not orders.** `current_shipping_id` is the shipment of the order. Two
  orders of one pack can share it, so a shipment count is
  `COUNT(DISTINCT current_shipping_id)`; `COUNT(*)` counts orders. Filter paid orders with
  `order_status`, and by date with `order_date`.
- **Always report coverage with the answer.** `logistic_type` is NULL while the type is
  unknown: the shipment was not read yet or could not be read, or the order has no shipment
  (`geography_availability` is `no_forward_shipment`, `not_enriched` or `partial`). Give
  `COUNTIF(logistic_type IS NOT NULL) / COUNT(*)` for the same filter. An unknown type is
  not "not Flex". When coverage is below 100%, the Flex count is a floor ("at least N"),
  never a total, and say how many orders have no known type.
- **Unknown zone.** A Flex shipment whose `province_name` is NULL is counted under
  `COALESCE(province_name, 'Unknown zone')`, so the zones add up to the distinct Flex total.
  Report how many Flex shipments have a known zone.
- **Split orders.** An order that ships in two packages carries one shipment id; the second
  package is not on the row. Say that the count can miss it.
- **Always NULL.** `province_code`, `postal_code`, `city_id`, `raw_province_ids` and the
  fetched and refresh columns have no source in this view, and `geography_is_due` is NULL,
  not FALSE. Group zones by `province_name`.

Example, Flex shipments of paid orders by zone for one month:

```sql
SELECT COALESCE(province_name, 'Unknown zone') AS zone,
       COUNT(DISTINCT current_shipping_id) AS flex_shipments
FROM `{client}_gold.gold_mercadolibre_order_geography_compat`
WHERE logistic_type = 'self_service' AND order_status = 'paid'
  AND order_date BETWEEN '2026-10-01' AND '2026-10-31'
GROUP BY zone
```

## Attribution

Product Ads delivery and MercadoLibre orders are separate. There is no
paid-click attribution window tying an order to an ad in these gold tables.

## Product Ads campaign settings by day

`gold_mercadolibre_ads_campaign_config_daily` has the settings Mercado Libre
campaigns bring: daily budget, strategy, ROAS or ACOS target, and status.
`bid` and `total_budget` are always NULL. Budget 0 stays 0. Currency comes
from the site.

- `fields_not_read` lists the columns this row did not read. An empty list means
  every watched field was read. NULL means the list was not recorded.
- `changed_fields` NULL is the first read of that campaign. Empty `''` means it
  was compared with the previous read and nothing changed.
- `date` is the day a change was read, not the day it was made. The change happened
  between `previous_read_date` and `date`, also when they are consecutive days.
  `days_since_previous_read` is the length of that gap.
- Every column is a state, not a daily amount. Never add budgets across days,
  or of different currencies.

## Typical questions → table

| Question | Table |
|---|---|
| Daily sales | `gold_mercadolibre_sales_by_day` |
| Best products | `gold_mercadolibre_order_items_current` |
| Stock, pauses or status on a day | `gold_mercadolibre_item_stock_daily` |
| Seller reputation | `gold_mercadolibre_seller_reputation_daily` |
| Ads spend | `gold_mercadolibre_ads_campaign_performance` |
| Product Ads budget, target or status on a past day | `gold_mercadolibre_ads_campaign_config_daily` |
| Cancelled orders by product | `gold_mercadolibre_orders_status_daily_compat` with `order_status = 'cancelled'` |
| Cancelled orders by reason | `gold_mercadolibre_orders_status_by_region_daily_compat` (`cancellation_category`) |
| Sales by province | `gold_mercadolibre_orders_current` joined to `gold_mercadolibre_order_geography_compat` |
| Flex shipments by zone | `gold_mercadolibre_order_geography_compat` |
| Current price with its discount | Not available |
