# Anti-patterns

| Don't | Do instead |
|---|---|
| Put a moving average or a second metric in a separate widget because "y only takes one column" | Add a second entry to y[] — each gets its own color, label and legend row (two or more `y` default to `chart: "line"` with the legend on) |
| Add a constant "target" column in SQL and plot it as a fake series to draw a threshold line | `reference_lines` on the widget |
| Give a KPI `trend` query its own `grain` param, or put a table `sparkline` column in a `group_by` table | Use a daily series query without `grain` for the trend; keep sparkline tables ungrouped |
| Write platform display names in SQL (`CASE source WHEN 'meta_marketing' THEN 'Meta Ads' ...`) | Return the connector key and set `type: "source"` on the table column or `source_icons: true` on the chart |
| Put SQL in the page spec | `save_query` → pin `query_version_id` |
| Nest `row` inside `row` | `row` → `stack` → `row` |
| Nest `stack` inside `stack` | Flatten or insert a `row` |
| Emit `color: "red"` or CSS | `#DC2626` or `means: "bad"` |
| Compute “vs previous period” in SQL | Page `comparison` param + KPI `compare: true`; use `previous_calendar_period` for month-to-date, `previous_period` for rolling windows |
| Leave `direction` default on cost KPIs | `lower_is_better` for CPA/CPC/ACOS |
| Use `#` markdown for the page title | Page `title` field is the H1 |
| Fake headings with bold paragraphs | Real `##` / `###` |
| Filter 3 of 4 widgets with a chip | Every widget’s query declares the param, or `ignores` |
| `bind` a param the query doesn’t declare | Fix the SQL placeholders first |
| Write `ARRAY_LENGTH(@platforms) = 0` for a `multi_select` | `COALESCE(ARRAY_LENGTH(@platforms), 0) = 0` — an empty ARRAY param arrives as NULL |
| Truncate category names in SQL (`LEFT`, `SUBSTR`, `REGEXP_REPLACE`) so the chart fits | Leave the warehouse text intact. The renderer ellipsis-truncates ticks and shows the full label on hover |
| Force `orientation: "horizontal"` only because labels are long | Horizontal is a ranking/readability choice, not a layout workaround |
| Assume `palette: "categorical"` still exists | Use `lucen` / `ocean` / `mono` / `org` |
| Promise you published the page | Send `preview_url`; human clicks Publish |
| Rewrite the whole PageSpec to move one widget or change a span | `get_page` then `upsert_page(slug, patch=[{op, id, ...}])`. A full rewrite can drop unrelated widgets |
| Send a full spec with new spans while `apply_layout_prefs` stays true | `patch` a `set` on span/height, or pass `apply_layout_prefs=false` if the user asked to redo the layout. Stored portal resizes otherwise overwrite the spans you wrote |
| `format: "number"` on a text or date column. It is accepted and does nothing useful | Use `text`, `date`, or omit `format` so the renderer infers |

## `sort` and `limit` are not the same field twice

`bar`, `pie`, `table` and `gallery` all declare `sort` and/or `limit`, and they do
**not** behave the same way. Getting this backwards fails in both directions, and
neither failure raises an error.

| Widget | Who applies `sort` / `limit` |
|---|---|
| `gallery` | **The executor.** It emits `media[<widget_id>].order` already sorted and already capped, and the renderer draws one card per entry — no sorting, no slicing of its own |
| `bar`, `pie`, `table` | **The executor.** It emits `widgets[<id>].order` (sorted, then capped). Shared result rows stay intact so another widget on the same query still sees every row. The renderer draws only those indices; `table` then paginates |

| Don't | Do instead |
|---|---|
| Trust SQL `ORDER BY` alone on a `bar` / `pie` / `table` and omit `sort` / `limit` | Set `sort` + `limit` on the widget when you want a ranked cap. SQL `LIMIT` is still right for huge scans |
| Rank and `LIMIT` a `gallery`'s query in SQL and leave `limit` off the widget | Set `sort` + `limit` on the widget. `limit` always bounds the cards drawn AND the number of media refs resolved, for every `media_platform` — caching only happens for `"meta"`, `"facebook_page"` and `"instagram"`; `"mercadolibre"` / `"tiendanube"` resolution is a cheap host/scheme check with no cache, but the same `limit` still caps how many of them get checked per render |
| Omit `limit` on a `table` with `type: "image"` and expect only the visible page to be resolved | Client pagination only skips `<img>` tags. The executor resolves every row in `widgets[<id>].order`. With a cached `media_platform` (`"meta"`, `"facebook_page"`, `"instagram"`) the schema now refuses the widget outright until `limit` is set to 60 or less — the same cap `gallery` carries, because the same INSERT + Graph API fetch is behind each ref. For `mercadolibre` / `tiendanube` it stays a judgement call (resolution is a scheme+host check), but `sort` + `limit` is still the right shape for a ranked table |
| Put `type: "image"`/`type: "link"` on a column of a `group_by` table without an `agg` | Every column of a grouped `table` still needs an explicit `agg` (or `agg: "none"`) — `_rates_declare_their_rollup` in `schemas.py` does not exempt image/link columns. Skipping it fails with a rollup error ("needs an explicit `agg`"), not an image-specific one, which reads as a confusing error if you don't know this rule already applies |
| Push a `gallery` past 60 cards | The schema refuses it. Narrow the query or add a filter param |

## Gallery

| Don't | Do instead |
|---|---|
| Feed a `gallery` (`media_platform: "meta"`) a campaign-grain query | Query at **ad grain**, so every row carries a creative id. For `"mercadolibre"` / `"tiendanube"`, query at **item/product grain** and select `thumbnail_url` into `media_id` |
| Point `media_id` at `campaign_id`, `ad_id` or `adset_id` (`"meta"`) | For Meta, `media_id` must be the **creative id** column. For `"mercadolibre"` / `"tiendanube"`, it must be the gold **`thumbnail_url`** column |
| Put a Meta CDN image URL in `media_id` for **`media_platform: "meta"`** and expect it to render | Lucen serves Meta creatives from its own bucket; Meta's URLs are signed and expire — only the creative id in `media_id` works. For `"mercadolibre"` / `"tiendanube"`, putting the final image URL in `media_id` is correct |
| Select any column into `media_id` for `"mercadolibre"` / `"tiendanube"` and assume it renders | It must be an `https` URL on `*.mlstatic.com` / `*.mitiendanube.com` — the executor validates the host before trusting it. A wrong column (an id, a name, a non-CDN URL) resolves to `missing`, not a rendering error |
| Put an organic `post_id` / `video_id` / Instagram `media_id` on `media_platform: "meta"` (the default) | Organic ids look like creative ids and get fetched as ad creatives, which fails. Set `media_platform: "facebook_page"` or `"instagram"` |
| Put the organic gold `image_url` in `media_id` | It is an expiring Meta CDN link and resolves to `missing`. Use `post_id` / `video_id` (`"facebook_page"`) or `media_id` (`"instagram"`) |
| Report a **`"meta"`** gallery as broken because the cards are grey on first load | First render is `status: "pending"`; the portal polls until the cache fills. `"mercadolibre"` / `"tiendanube"` render immediately — grey cards there would be a real bug |
| Give a card 6 metrics | 4 is the schema maximum, and the readable maximum on one card |
| `on_click` a gallery with `value_from: "category"` or `"series"` | `value_from: "column"` + `column`. A card has neither axis, so the other two resolve to nothing and the click does nothing at all |
