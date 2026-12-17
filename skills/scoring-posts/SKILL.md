---
name: scoring-posts
description: Scores a fetched post ledger on fit, hook, and on-screen performance, writes the patterns behind what performed, and updates the saved history for the next run. Use when the post-scorer subagent is scoring posts for the wrap-up in self or competitors mode.
user-invocable: false
---

# Score posts

Read `brief.md`, the `posts.md` path and mode from the delegation prompt, and every file in `history/` if it exists. Do not open a browser. Do not add posts that are not in the ledger. Do not treat a missing metric as a low metric.

Score each post on its own. A judgment needs a phrase copied from that post's `verbatim`, `on_screen_text`, or `visual` line. If you cannot point at the ledger, the judgment is `unclear`, not a guess.

## Numbers

Use only numbers that appear in `posts.md` or in `history/`. To compute, first read a shown count as a number (`14.5K` is 14,500 and `1.2M` is 1,200,000), and write the formula with the original text, for example `engagement = (1,203 + 48 + 61 + 210) / 14.5K = 10.5%`.

- `baseline`: for each account and platform, the median of the numeric `grid_views` in its account block, leaving out pinned tiles and `not visible`. Show the list and the median. With fewer than 5 numbers, the baseline is `unclear`.
- `vs_baseline`: views divided by that account's baseline, for example `3.4x`.
- `engagement`: (likes + comments + shares + saves) divided by views, using only the counts that are shown. Name the counts that were missing.
- Age: a post under 3 days old (from `posted`) is `too_new`. Its views are still climbing. Score it, but leave it out of patterns.

## Judgments

Use these fields. Do not collapse them into one vibe score.

- `icp_fit`: 0 to 4. Would the brief's ICP recognize themselves in the verbatim line or on-screen text?
- `hook`: 0 to 4. Is there a concrete first line, on-screen text, or first picture, rather than a logo and a slogan?
- `proof`: `shown`, `claimed`, or `absent`. `shown` means the ledger's visual or quote shows the product, a result, or a demo. A bare superlative is `claimed`.
- `performance`: `top` (vs_baseline 3x or more), `above` (1.5x to 3x), `typical` (0.67x to 1.5x), `below` (under 0.67x), `too_new`, or `unclear` (no views or no baseline).
- `comment_intent`: `buying`, `curious`, `none`, or `not visible`. Use `not visible` unless comments are written in the ledger.
- `format`: `talking_head`, `voiceover`, `screen_demo`, `greenscreen`, `ugc`, `skit`, `stitch_duet`, `slideshow`, `static`, `long_form`, or `other`.
- `takeaway`: one sentence about what we could learn. It must name something present in the post.

## Bands

`self`:

- `pass`: `icp_fit` 3 or more and `hook` 3 or more, and the takeaway names a specific line or visual. A `top` or `above` post also passes when `hook` is 3 or more.
- `review`: one of those is 2, or `proof` is `claimed` and the rest would pass.
- `drop`: `icp_fit` 1 or less, the verbatim line is empty, or the post is a giveaway, engagement bait, or an unrelated trend.

`competitors`:

- `viral`: `performance` is `top`.
- `strong`: `performance` is `above`.
- `normal`: everything else, including `unclear` and `too_new`.

Add `product_fit` to every `viral` or `strong` competitor post: `direct` (the same pain or job our product handles), `adjacent` (same audience, different job), or `none`. Name the line from `brief.md` `product` or `pain` that it matches.

## Write scores.md

Write `scores.md` beside `posts.md`. Start with the baselines, then one block per post.

```markdown
# Scores

## baselines
- @ourhandle tiktok: grid [14.5K, 3.2K, 980, 4.4K, 5.1K] median 4.4K

## p1
band: pass
icp_fit: 3
hook: 4
proof: shown
performance: above
vs_baseline: 14.5K / 4.4K = 3.3x
engagement: (1,203 + 48 + 61 + 210) / 14.5K = 10.5%
comment_intent: not visible
format: screen_demo
evidence: "exact phrase from the ledger"
product_fit: not applicable
takeaway:
```

## Write findings.md

Write `findings.md` beside `scores.md`. Compare the `top` and `above` posts with the `typical` and `below` ones, leaving out `too_new`. Write 3 to 5 patterns. Each pattern names what differs (hook type, format, length, topic, on-screen text, sound, posting day) and the post ids on each side. A pattern backed by a single post is labelled `hunch`.

```markdown
# Findings

mode: self
run: runs/<folder>

## f1 Problem-first on-screen text beats product-first
evidence: p1, p4, p7 (top or above) open with a pain line on screen. p2, p5 (below) open on the logo.
confidence: strong | medium | hunch
vs_history: confirms L2 | new | contradicts L3
for_next_week: Open with the pain line in the first frame.
```

In `competitors` mode, add for each competitor where they went viral (topics, formats, which posts) and a `product_angle` line on each pattern: how our product could use it, or `none` with the reason.

## Update history

`self` and `competitors` only. Create `history/` and any missing file from the headers below. Keep the files short. They are what the next run reads.

`history/self-performance.md` (`self` mode). One row per post, keyed by URL. If the URL is already in the table, update its metrics, performance, and `last_seen`, and keep `first_seen`. Otherwise add a row.

```markdown
# Self performance

| first_seen | last_seen | platform | url | posted | format | hook (8 words max) | views | engagement | vs_baseline | performance | note |
|---|---|---|---|---|---|---|---|---|---|---|---|
```

`history/competitor-wins.md` (`competitors` mode). Add one row for each `viral` post whose URL is not already there.

```markdown
# Competitor wins

| run | competitor | platform | url | posted | format | hook (8 words max) | views | vs_baseline | pattern | product_fit |
|---|---|---|---|---|---|---|---|---|---|---|
```

`history/learnings.md` (both modes). At most 15 bullets. For each finding, confirm the matching bullet (add this run and raise its count), add a new bullet, or mark it `contradicted`. Delete a bullet after it has been contradicted twice, or when it has not been confirmed in the last 6 runs. Keep each bullet to one line.

If the delegation says another scorer is running at the same time, do not edit `history/learnings.md`. Write the bullets you would add, confirm or contradict to `learnings-proposed.md` in your run folder instead, one per line, and the parent applies them.

```markdown
# Learnings

- L1 [self] Pain line on screen in the first frame. Confirmed 3x, last runs/2026-12-17-0930-self. Evidence: 3.3x and 4.1x vs baseline.
```

`history/ideas-log.md` (`self` mode). If a scored post's hook or caption matches a logged idea that has an empty `posted_url`, fill in the URL. That is how next week's plan gets checked against real results.

Return only the band counts, the number of findings, the history rows added and updated, and the file paths.
