# YouTube (Analytics)

Channel analytics of a YouTube channel whose owner connected a Google account,
read through the YouTube Analytics API (`yt-analytics.readonly`, non-monetary
reports). Not Apify YouTube scrapes (`gold_youtube_with_lifecycle`): different tables,
different meaning. A brand is
filtered by the Google identity on its connection (`google_sub`), which is a
Google account and not a `UC...` channel id. One Google identity owns at most one
channel. Channel title, video titles, publish dates and duration come from the YouTube Data
API and exist only for a connection that granted `youtube.readonly`; elsewhere those columns are
NULL and a video is known by its id only. There is no property map.

## Tables and grain

| Table | Grain | Use for |
|---|---|---|
| `gold_youtube_analytics_channel_day` | google_sub / date | Channel views, engaged views, watch time, engagement and subscriber movement per Pacific day, plus `channel_id` and `channel_title` (NULL without `youtube.readonly`) |
| `gold_youtube_analytics_video_day` | google_sub / video_id / date | The same metrics per video and Pacific day, for the most viewed videos (at most 200) of each load's window, plus `video_title`, `published_at` and `duration_seconds` (NULL without `youtube.readonly`, or for a video the latest snapshot does not list) |

## Additive / non-additive

Dates are Pacific (America/Los_Angeles) calendar days, as YouTube reports them: they
do not line up with a UTC or Argentina day.

Both tables share these columns. Additive across days (and, in the video table, across
videos): `views`, `engaged_views`, `estimated_minutes_watched`,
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
missing day as zero views. `gold_youtube_analytics_video_day` is the top videos of each
load, not every video the channel has: a video with no row for a day is not proof it had no
views, and summing it over videos is not the channel total (use the channel table for that).
Use `video_title` when it is filled; when it is NULL say "video <id>" and never guess a title. Per day, the
video table's `estimated_minutes_watched` summed over videos is about 3% below the channel table's:
this is a difference on YouTube's side, so do not expect them to match to the minute. Do not join to `gold_youtube_with_lifecycle` (a different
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
| What is the average view duration for the month? | `gold_youtube_analytics_channel_day` (sum minutes * 60 / sum engaged_views, not an average of the daily column) |
| Which videos got the most views last week? | `gold_youtube_analytics_video_day` (sum `views` per `video_id`, show `video_title`) |
| How long is each video? | `gold_youtube_analytics_video_day` (`duration_seconds`, one value per video) |
