# YouTube (Analytics)

Channel analytics of a YouTube channel whose owner connected a Google account,
read through the YouTube Analytics API (`yt-analytics.readonly`, non-monetary
reports). Not the YouTube Data API and not Apify YouTube scrapes
(`gold_youtube_with_lifecycle`): different tables, different meaning. A brand is
filtered by the Google identity on its connection (`google_sub`), which is a
Google account and not a `UC...` channel id. One Google identity owns at most one
channel. Channel title, video titles and publish dates are not available under this
scope. There is no property map.

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_youtube_analytics_channel_day` | google_sub / date | Channel views, engaged views, watch time, engagement and subscriber movement per Pacific day |

## Additive / non-additive

Dates are Pacific (America/Los_Angeles) calendar days, as YouTube reports them: they
do not line up with a UTC or Argentina day.

Additive across days: `views`, `engaged_views`, `estimated_minutes_watched`,
`likes`, `dislikes`, `comments`, `shares`, `subscribers_gained`,
`subscribers_lost`, `net_subscribers`, `videos_added_to_playlists` and
`videos_removed_from_playlists`.

Not additive: `average_view_duration` (seconds) and `average_view_percentage`.
Never sum or average them across days. A period's average view duration is
`estimated_minutes_watched * 60 / engaged_views` over the period. A period's average view
percentage cannot be rebuilt (video length is not available under this scope).

`views` counts a view from the first frame since 2025-04-30. `engaged_views` is the
older definition. Studio's headline card can differ from these series.

NULL means YouTube did not return that value yet or at all, never zero. The newest
days arrive piecemeal: each group of metrics becomes ready on its own day, so the
latest rows can have `views` filled and `subscribers_gained` NULL. `dislikes` is
NULL for channels where YouTube does not return it. A day with no activity may have
no row at all.

## Ratios

No rates are stored. Divide after you aggregate.

## Do not join / do not sum

Do not sum `average_view_duration` or `average_view_percentage`. Do not read a
missing day as zero views. Do not join to `gold_youtube_with_lifecycle` (a different
source) as if both measured the same channel.

## Attribution

None. These are organic channel counters with no attribution window. Recent days are
re-read on every run and can change.

## Typical questions → table

| Question | Table |
|---|---|
| How many views did the channel get last week? | `gold_youtube_analytics_channel_day` (sum `views` over the Pacific days) |
| How much watch time? | `gold_youtube_analytics_channel_day` (sum `estimated_minutes_watched`) |
| Did the channel gain subscribers this month? | `gold_youtube_analytics_channel_day` (sum `net_subscribers`) |
| What is the average view duration for the month? | `gold_youtube_analytics_channel_day` (sum minutes * 60 / sum views, not an average of the daily column) |
