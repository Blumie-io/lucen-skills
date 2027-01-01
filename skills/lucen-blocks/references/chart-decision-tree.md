# Chart decision tree

Choose the widget from the **question**, not from a gallery. Overview first,
then trend, then comparison, then detail (Dublin-style dashboards: headline
KPIs with period arrows, time series under them, tables last).

Walk this tree top to bottom. Stop at the first match. Then see
[widget-catalog.md](widget-catalog.md) for props.

```
What is the user trying to see?
│
├─ One headline number for this period (optionally vs last period)
│    └─ kpi
│         compare: true (default) + page comparison param
│         set value.direction: higher_is_better | lower_is_better | neutral
│
├─ How a metric moved over time
│    └─ timeseries  (x = date/time column)
│         ├─ one metric, emphasis on magnitude → chart: "area"
│         ├─ one or more metrics, overlays / crossings → chart: "line"
│         └─ discrete buckets (weeks as categories, not a continuous axis)
│              → chart: "bar"
│         series: grouping column when the user wants one line/area per
│         channel, campaign, …  (palette on the widget; series_colors only
│         for a named hex)
│         one metric plus a derived one (a moving average alongside the raw
│         value) → two y[] entries on the same widget, not series
│
├─ Which categories rank or compare (not time)
│    └─ bar  (x = category)
│         ├─ ranking a list of named items (ad groups, SKUs) → orientation:
│         │    "horizontal" is easier to scan, not required. Do not shorten
│         │    names in SQL; the renderer truncates ticks with a hover tooltip
│         ├─ a second grouping column that repeats per x → series (stacked)
│         └─ parts of a whole, 2–8 slices, all values ≥ 0, looks like a share
│              (column name has pct/percent/share/rate, or values sum ~100 / ~1)
│              → pie  (donut: true if you want a hole)
│              Never pie for ranking, time, or more than 8 categories.
│         └─ many items (more than 8) of very different sizes, the user wants
│              the share of the whole and the big ones to stand out, all
│              values ≥ 0 → treemap  (color_by to group tiles, limit up to 30;
│              the widget folds the rest into one "Other · N" tile)
│
├─ Relationship between two measures across items (results vs cost per result)
│    └─ scatter  (name = item column, x and y = the two measures)
│         size → a third measure as dot area; series → colour by a column;
│         reference_lines → an average or a target on either axis
│         at most 200 dots: more than that → table, or cap in SQL
│
├─ Conversion through an ordered pipeline (impressions → clicks → purchases)
│    └─ funnel
│         steps: ColumnSpec[] (min 2) from a **single result row**
│
├─ Where the money goes: sales minus costs down to what is left
│    ├─ Finance profit of the page client → waterfall with source: "finance",
│    │    currency, no data, no steps. The page needs a client.
│    └─ a query's one result row → waterfall (steps with kind start / plus /
│         minus / total; the total is computed, a null step reads "not set"
│         and the total is partial)
│
├─ Which ad creatives, products, or catalog items are working (the user wants to SEE them)
│    └─ gallery
│         `"meta"`: ad grain; media_id = Meta creative_id; title_column = ad name
│         `"facebook_page"`: post grain (media_id = post_id) or reel grain (media_id = video_id)
│         `"instagram"`: organic media grain; media_id = media_id (never image_url)
│         `"mercadolibre"` / `"tiendanube"`: item/product grain; media_id = thumbnail_url; title_column = item name
│         metrics: up to 4; sort + limit ARE applied here (executor)
│
├─ Exact values, many rows (>15), mixed column types, or "show me the data"
│    └─ table
│
└─ Explanation, caveats, or section chrome
     └─ markdown
          ## Section → Lucen // SECTION // chrome
          Page title is the H1 — do not use # in markdown for the page name
```

## Default page shape

This shape is for a request that is **really** generic — the user asked for "an
overview" and, when you asked about `plan_page`'s open decisions, said "you decide" or
confirmed KPIs + trend + breakdown. It is never the answer to a one-line request
that names a subject: "tablero de creatividades" is a creatives page (`gallery`),
"embudo" is a `funnel`, "evolución" is a `timeseries`. Ask first (see SKILL.md
"Before you build"); then, for a confirmed generic overview, compose this and stop:

1. KPI strip (row of 3–4 `kpi`, `span` 4 or 3)
2. One primary `timeseries` (`chart: "area"` or `"line"`, `height: "md"`)
3. Comparison row: `bar` (span 8) + optional `pie` (span 4) **only** if the
   pie rule above holds
4. `table` last if they will want to scan rows

See [layout-recipes.md](layout-recipes.md) for the JSON.

## Hard stops

| Situation | Do not use | Use instead |
|---|---|---|
| Time on X | `bar` as the first choice | `timeseries` |
| "Show me the creatives" | `table` of ad names | `gallery` (ad-grain for meta; item/product-grain for mercadolibre/tiendanube) |
| Ranking a long list of names | `pie` | `bar` (horizontal is easier to scan; vertical is fine — never truncate names in SQL) |
| >8 categories as a share | `pie` | `treemap` (the big ones stand out), `bar` (`limit` 8–15, applied by the executor) or `table` |
| Time on X | `scatter` | `timeseries` |
| More than 200 items on a scatter | `scatter` | `table`, or `ORDER BY` + `LIMIT 200` in SQL |
| Negative values | `treemap` | `bar` or `table` (a treemap cannot draw a negative area) |
| vs previous period | extra SQL | page `comparison` + KPI `compare: true`. Pick the mode: month-to-date or "mes anterior" → `previous_calendar_period`; rolling N-day window → `previous_period`; seasonality → `previous_year`. Set the param `default` to match; do not leave `previous_period` for a monthly summary |
| Many rows or a time series as waterfall steps | `waterfall` | `table` or `timeseries` (a waterfall reads one row) |
| Cost / CPA / ACOS KPI | default `direction` | `lower_is_better` |
| Threshold colouring (ACOS > 100%) | hex `"red"` | `emphasis` + `means: "bad"` |
| Fixed target or threshold line | extra SQL column | `reference_lines` |

For "is this number moving?" add a KPI `trend`; for "which rows are moving?" add a table column with `type: "sparkline"`.
