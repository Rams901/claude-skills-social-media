---
name: fetching-posts
description: Reads live TikTok, YouTube, X, and ad-library posts through Claude in Chrome and writes a source-backed post ledger with on-screen metrics. Use when the post-scout subagent is collecting posts for the loop in self, competitors, or ads mode.
user-invocable: false
---

# Fetch posts

Use the `claude-in-chrome` tools already connected in this session, including `tabs_context_mcp` and `browser_batch`. Do not invent tool names. If no browser tool is available, stop and write `status: blocked` with the reason `chrome not connected`.

Read `brief.md`. The delegation prompt gives the mode, the run folder, the limits, and any extra focus.

- `self`: open each account under `own_accounts`.
- `competitors`: open each account under `competitors`, up to 4 competitors. An extra focus names one competitor: open only that one.
- `ads`: open only the one or two sources listed under `sources`. Add the extra focus to the query. It is not another source.

## URLs

Replace `HANDLE` with the handle without `@`. Replace `QUERY` with the brief's first query, plus the extra focus if one was given. Write each space as `%20`.

Account pages (`self` and `competitors`):

- TikTok profile: `https://www.tiktok.com/@HANDLE`
- YouTube channel videos: `https://www.youtube.com/@HANDLE/videos`
- YouTube Shorts: `https://www.youtube.com/@HANDLE/shorts`

Search and ad pages (`ads`):

- `tiktok`: `https://www.tiktok.com/search/video?q=QUERY`
- `tiktok_creative_center`: `https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en`. Set the region, industry, objective, and period filters from `brief.md` (`creative_center` block). Leave them at the page default if the brief has none.
- `youtube`: `https://www.youtube.com/results?search_query=QUERY`
- `x`: `https://x.com/search?q=QUERY&src=typed_query&f=live`
- `meta_ad_library`: `https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&q=QUERY&search_type=keyword_unordered&media_type=all`

## Browse

Work in the Chrome tab group for this session. For each page:

1. Open the URL in a new tab.
2. If the page is a login wall, checkpoint, or CAPTCHA that hides the posts, do not type credentials and do not solve it. Mark that source `blocked` and move on. A login popup with a close (X) or "Continue as guest" button is not a wall: close it once. If it comes back and hides the posts, mark the source `blocked`.
3. Dismiss a cookie banner only when it covers the posts. Choose reject or necessary-only when that option is shown.
4. Scroll at most 3 times on a grid or results page.

Allowed clicks: search box, cookie dismiss, closing a login popup, "Continue as guest", the Creative Center filters, the Latest and Popular sort tabs on a profile or channel, opening a post or video to read it, "see more" or "more" on a caption, and the back button. Never click Follow, Subscribe, Like, Share, Save, Comment, Duet, Stitch, Promote, Boost, Publish, Pay, Buy, or a sign-in submit. Do not type into comment boxes.

Do not let a video play with sound in the background longer than needed. Pause it once you have read the page.

### Account pages (`self` and `competitors`)

For each account and platform:

1. On the Latest view (the default), write the view counts under the first tiles into the account block as `grid_views`, exactly as shown (for example `12.3K`), in grid order, up to the limit. Write `not visible` for a tile with no count. Pinned posts come first on TikTok: mark them `(pinned)`.
2. Write the follower or subscriber count if the header shows it.
3. `self`: open posts from newest to oldest, up to the limit, and record each one.
4. `competitors`: click the Popular sort if the page has one and open the top 4. Then go back to Latest and open the 2 newest. If there is no Popular sort, open the 4 tiles with the highest grid views and the 2 newest. Set `why_it_is_here` to `popular` or `recent`.

### Search and ad pages (`ads`)

Record posts until the ledger has 12, or the source runs out of distinct posts. Open a TikTok or YouTube result to read its metrics when the results page does not show them.

## Record

Record only what is on screen. Copy each metric exactly as shown, with its unit (`1.2M`, `3 days ago`). If it is missing, write `not visible`. Do not estimate, convert, or add numbers up. Quote the caption, title, or readable subtitles. A paraphrase is not a quote.

Where the metrics are shown:

- TikTok video page: likes, comments, saves (bookmarks), and shares in the side rail. Views are usually only on the profile grid: copy the tile's count into `views` and write `views_from: grid`. Post date is under the author name.
- YouTube watch page: views and date under the title (expand the description if needed), likes on the like button, and the comment count above the comments. A Short shows likes and comments in the side rail, and its views are on the Shorts grid.
- TikTok Creative Center: likes, CTR, budget level, objective, and industry as shown on the ad card or detail page.

Take a screenshot of the opening frame of every TikTok post and every Short, and of the thumbnail of every long YouTube video. On these platforms the first frame is the hook. Save it under `<run folder>/shots/` and put the path on the post.

## Write the ledger

Write `posts.md` in the run folder. Keep the field labels. Leave out a field that does not apply to the platform (for example `ctr` outside Creative Center).

```markdown
# Posts

mode: self
status: ok
sources:
  - name: tiktok @ourhandle
    state: ok
  - name: youtube @ourchannel
    state: blocked
    reason: consent wall

## accounts

- account: @ourhandle
  platform: tiktok
  role: self
  followers: 8,412
  grid_views: [2.1K (pinned), 14.5K, 3.2K, 980, not visible, 4.4K]

## p1
platform: tiktok
account: @ourhandle
role: self
url:
posted: 3d ago
length: 0:27
views: 14.5K
views_from: grid
likes: 1,203
comments: 48
shares: 61
saves: 210
ctr: not visible
verbatim: |
  caption or title, word for word
on_screen_text: |
  text shown on the video in the first seconds, word for word, or none
sound: sound name as shown, or not visible
hashtags: "#tag1 #tag2"
visual: one sentence describing what is actually shown in the first frame
screenshot: runs/.../shots/p1.png
why_it_is_here: recent
```

`role` is `self`, `competitor`, or `search`. Set `status` to `ok` when every source returned posts, `partial` when at least one is blocked and another has posts, and `blocked` when none does. Number posts `p1`, `p2`, in the order read.

Return to the parent only: status, post count, blocked sources, and the file path. Do not paste the posts.
