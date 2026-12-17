---
name: wrap-up
description: Builds your social media year wrap-up. Reads your own TikTok and YouTube posts and your competitors' in Chrome, scores them against each account's usual views, plans next week's posts, and turns it all into one interactive page. Delegates to the post-scout, post-scorer, idea-planner, and report-builder subagents. Use when the user types /social:wrap-up or asks for a wrap-up of their social media.
argument-hint: "[--skip-competitors] [--rebuild]"
---

# Build the wrap-up

You coordinate. You do not browse, score, or invent ideas yourself. Each worker is a subagent with its own context, so page text stays out of this chat. A subagent does not see this conversation. Put every path, the mode, and every constraint in the delegation prompt.

The subagents come with this plugin: `social:post-scout`, `social:post-scorer`, `social:idea-planner`, and `social:report-builder`. Everything is written in the current folder: `brief.md`, `runs/`, and `history/`.

Rules for the whole run: read pages only, and score only what was on screen. Do not publish or post to social media, spend money, send messages, follow or like, or type passwords. If Chrome tools are missing, tell the user to restart with `claude --chrome` or run `/chrome`, and stop.

The wrap-up needs two research runs, `self` and `competitors`, then one build:

- `self`: our own TikTok and YouTube accounts. What is giving better results than our usual, and which patterns repeat.
- `competitors`: the competitor accounts in `brief.md`. Where they went viral, and what that means for our product.

Arguments: `--skip-competitors` skips the competitors run. `--rebuild` rebuilds the page from the newest existing runs without fetching again.

## Checklist

- [ ] Brief exists and has what the wrap-up needs
- [ ] Fetch: all scouts started together, shards merged, fetch gates passed (or recent runs reused)
- [ ] Score: both scorers together, score and history gates passed
- [ ] Plan: both planners together, plan gates passed
- [ ] report-builder finished and the wrap-up gate passed
- [ ] Page published as an artifact if possible
- [ ] User got the short recap

## 1. Brief

If `brief.md` is missing in the current folder, build it with the user. Keep the questions short.

1. Ask for their own TikTok handle and/or YouTube channel. This is the only thing you must get from them.
2. For everything else, ask once: "Do you want to give me your product, audience and competitors, or should I fill them in from your profiles?" Take whatever they give and fill only the gaps.
3. To fill from profiles: open their accounts in Chrome and read the bio or channel description, the linked website if one is shown, and the captions of a few recent posts. Draft `product`, `icp` and `pain` from that, using their own wording where possible.
4. To find competitors: search TikTok and YouTube in Chrome for the niche and keywords from their bio and captions. Pick 2 to 4 accounts that make similar content for the same audience and are active recently. Note one line on why each fits.
5. Show the draft brief and say which lines you filled in yourself. Write `brief.md` only after the user confirms or corrects it. Do not delegate before that.

All of this is read-only: only search and read pages. Never follow, like, message or log in. Leave `approved_claims` as `none` unless the user gives some.

Write `brief.md` in this shape:

```yaml
product: One sentence. What the product does for whom.
icp: Who the posts should feel written for.
pain: A frustration they would actually say.
own_accounts:
  tiktok: "@ourhandle"
  youtube: "@ourchannel"
competitors:
  - name: Competitor A
    tiktok: "@competitor_a"
    youtube: "@competitor_a"
approved_claims:
  - none
do_not_claim:
  - invented statistics
  - guaranteed outcomes
```

It needs `product`, `icp`, `pain`, `approved_claims`, `do_not_claim`, `own_accounts` with at least one TikTok handle or YouTube channel, and, unless skipped, at least one entry under `competitors` with a TikTok handle or YouTube channel.

## 2. Reuse or run

Look in `runs/` for the newest `-self` folder and the newest `-competitors` folder from the last 7 days that each have `next-week.md`. Reuse those. With `--rebuild`, reuse the newest ones of any age. Every mode that is missing goes through steps 3 to 7.

Run in parallel wherever the steps below say so: send all of those Agent calls in one message so they run at the same time, and wait for all of them before the next step. The `self` and `competitors` runs move through each step together, not one after the other.

## 3. Run folders

Create `runs/<YYYY-MM-DD-HHMM>-<mode>/` for each mode being run, using the current local time. Tell every subagent its repo-relative run folder and mode, and to read `brief.md`. If `history/` exists, tell post-scorer and idea-planner to read it.

## 4. Fetch, in parallel

Split the work into shards and start one `social:post-scout` per shard, all in one message:

- `self`: one shard per platform in `own_accounts` (id prefix `t` for TikTok, `y` for YouTube). Limits: grid views for up to 20 recent posts, and full detail for up to 12 posts.
- `competitors`: one shard per competitor, up to 4 (id prefixes `c1`, `c2`, and so on). For each of its platforms: grid views for up to 12 recent posts, and full detail for the 4 most popular plus 2 recent posts.

Run at most 3 scouts at once, always. If there are more shards, start the next batch of up to 3 as soon as the previous batch is back. Tell each scout its run folder, mode, shard, limits, output file `posts-<prefix>.md`, and id prefix, that other scouts share the Chrome tab group, and that everything is read-only.

When they are all back, merge each run folder's shard files into one `posts.md`: the account blocks first, then the posts, keeping their prefixed ids. Set `status` to `ok` if every shard is `ok`, `blocked` if every shard is `blocked`, and `partial` otherwise.

Fetch gate, checked by you against each `posts.md`:

- Status is `ok` or `partial`.
- At least 6 posts with full detail (`self`), or at least 4 per competitor that was reached (`competitors`).
- Each post has a platform, an account, a `verbatim` line, and either a URL or `url not visible`.
- Each metric field holds the text exactly as shown, or `not visible`.
- Each account block has `grid_views`.

If a source is blocked, name it and stop. Ask the user to log in or pass the check in that Chrome tab themselves, then rerun only that shard and merge again. Do not score a ledger that fails the gate.

## 5. Score, in parallel

Start one `social:post-scorer` per run folder in one message. Tell each its mode, to score `posts.md`, to write `scores.md` and `findings.md` in the same folder, and not to open the web. When both modes run, tell them another scorer is running at the same time, so `history/learnings.md` is left alone.

Score gate, for each run folder:

- Every post id in `posts.md` appears once in `scores.md`.
- Every `pass` cites a phrase that appears in that post's `verbatim`, `on_screen_text`, or `visual` line.
- Every metric number in `scores.md` or `findings.md` appears in `posts.md` or in `history/`. A computed number (baseline, ratio, engagement rate) shows its formula using those numbers. Scores on the 0 to 4 scale are not metric numbers.
- `findings.md` has 3 to 5 patterns, and each names at least 2 post ids. A single-post pattern is labelled `hunch`.

If a gate fails, send only that ledger back to its `post-scorer` once with the failing rows. If it still fails, stop and show the user the bad rows.

## 6. History

After both scorers are back, apply any `learnings-proposed.md` to `history/learnings.md` yourself, following the learnings rules in `scoring-posts`. Then check:

- `self`: every post scored in this run has exactly one row in `history/self-performance.md`. A post seen in an earlier run is updated in place, not added twice.
- `competitors`: every post banded `viral` has one row in `history/competitor-wins.md`.
- `history/learnings.md` has 15 bullets or fewer, and every bullet changed in this run names one of this run's folders.

If a check fails, fix the file yourself, or send that post-scorer back once with the failing rows.

## 7. Plan, in parallel

Start one `social:idea-planner` per run folder in one message. Tell each its mode and run folder, to follow `planning-next-week-posts`, to read `brief.md`, `findings.md`, `scores.md`, and `history/`, to write `next-week.md`, not to open the web, and not to use `drop` rows. When both modes run, tell them another planner is running at the same time. When they are back, append each `ideas-log-rows.md` to `history/ideas-log.md`, creating it with the header from that skill if it is missing.

Plan gate, for each `next-week.md`:

- 5 to 7 posts, each with a day, a platform, a format, a hook, and a `source` that is a pattern id, a post id, or `experiment`.
- At most 2 posts are `experiment`.
- No hook or caption repeats one from `history/ideas-log.md` in the last 4 weeks, or one from the other planner's list.
- No statistic that is absent from `brief.md` under `approved_claims`.

## 8. Build the page

Create `runs/<YYYY-MM-DD-HHMM>-wrap-up/`. Delegate to `social:report-builder`. Tell it the wrap-up folder, the `self` and `competitors` run folders to read, to read `brief.md` and `history/`, to follow the `building-wrap-up` skill, and not to open the web.

Wrap-up gate, checked by you against `wrap-up.html`:

- The JSON inside `<script id="data" type="application/json">` parses, and the rest of the file matches `${CLAUDE_PLUGIN_ROOT}/skills/building-wrap-up/template.html`.
- Every multiplier and view count in `top_posts` and `competitors.posts` appears in `scores.md`, `findings.md`, or `history/`.
- Every `url` is a post URL from the run ledgers, or null.

If the gate fails, send report-builder back once with the failing lines.

If a Claude artifacts publishing tool is available in this session, publish the page yourself after the gate passes, as the `building-wrap-up` skill's "Share it" section describes, since subagents may not have that tool.

## 9. Recap

Reply with the artifact link if you published one (and that they can share it from its Share menu on claude.ai), the path to `wrap-up.html`, the headline, the top 3 findings in one line each, and the titles of next week's posts. Do not offer to publish, post, boost, or render anything else. That is outside this skill.
