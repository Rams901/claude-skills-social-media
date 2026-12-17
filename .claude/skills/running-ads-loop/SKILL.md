---
name: running-ads-loop
description: Runs the social research loop by delegating to post-scout, post-scorer, idea-planner, and report-builder. Modes are self (our own TikTok and YouTube performance), competitors (where competitors went viral, compared to our product), ads (ad ideas from search and ad libraries), and wrap-up (a year wrap-up page covering both). Use when the user types /running-ads-loop or asks to analyze our posts, check competitors, plan next week's posts, or build a wrap-up in this repo.
argument-hint: "self | competitors | ads | wrap-up [optional focus, such as a competitor name] [--analyze-only]"
disable-model-invocation: true
---

# Run the loop

You coordinate. You do not browse, score, or invent ideas yourself. Each worker is a subagent with its own context, so page text stays out of this chat. A subagent does not see this conversation. Put every path, the mode, and every constraint in the delegation prompt.

## Arguments

The first word of `$ARGUMENTS` is the mode:

- `self`: our own TikTok and YouTube accounts. What is giving better results, and which patterns repeat. Saves results to `history/` so the next run builds on them.
- `competitors`: the competitor accounts in `brief.md`. Where they went viral, and what that means for our product.
- `ads`: the original ad-idea loop over search results and ad libraries.
- `wrap-up`: a year wrap-up page (`wrap-up.html`) with views summaries, best posts, patterns, the competitor check, action items, and next week's plan. See step 7.

If the mode is missing, ask which one. The rest of `$ARGUMENTS` is an optional focus. Pass it through. It does not replace `brief.md`. If `--analyze-only` is present, stop after step 5 and skip ideas.

## Checklist

- [ ] Brief exists and has what this mode needs
- [ ] Run folder created
- [ ] post-scout finished and the fetch gate passed
- [ ] post-scorer finished and the score gate passed
- [ ] History updated and the history gate passed (`self` and `competitors`)
- [ ] idea-planner finished and the idea gate passed (unless `--analyze-only`)
- [ ] `wrap-up`: report-builder finished and the wrap-up gate passed
- [ ] User got the short recap

## 1. Brief

If `brief.md` is missing, ask for what the mode needs, write `brief.md` in the shape of `brief.example.md`, and wait for the user to confirm it. Do not delegate before that.

- Every mode: `product`, `icp`, `pain`, `approved_claims`, `do_not_claim`.
- `self`: `own_accounts` with at least one TikTok handle or YouTube channel.
- `competitors`: at least one entry under `competitors` with a TikTok handle or YouTube channel.
- `ads`: `queries` and one or two `sources`. Sources are only `x`, `meta_ad_library`, `tiktok`, `tiktok_creative_center`, and `youtube`.

## 2. Run folder

Create `runs/<YYYY-MM-DD-HHMM>-<mode>/` using the current local time. Tell every subagent that repo-relative path and the mode. Tell them to read `brief.md`.

If `history/` exists, tell post-scorer and idea-planner to read it. The files are described in step 5.

## 3. Fetch

Delegate to `post-scout` and wait until it finishes. Prompt it with the run folder, the mode, the optional focus, and these limits. Everything is read-only.

- `self`: each account in `own_accounts`. Grid views for up to 20 recent posts per account, and full detail for up to 12 posts per account.
- `competitors`: up to 4 competitors. For each competitor and platform, grid views for up to 12 recent posts, and full detail for the 4 most popular plus 2 recent posts.
- `ads`: the brief's sources, 8 to 12 posts.

Fetch gate, checked by you against `posts.md`:

- Status is `ok` or `partial`.
- At least 6 posts with full detail (`self` and `ads`), or at least 4 per competitor that was reached (`competitors`).
- Each post has a platform, an account, a `verbatim` line, and either a URL or `url not visible`.
- Each metric field holds the text exactly as shown, or `not visible`.
- `self` and `competitors`: each account block has `grid_views`.

If a source is blocked, name it and stop. Ask the user to log in or pass the check in that Chrome tab themselves, then delegate to `post-scout` again for the missing source only. Do not score a ledger that fails the gate.

## 4. Score

Delegate to `post-scorer` and wait. Tell it the mode, to score `posts.md`, and to write `scores.md` and `findings.md` in the same folder. Tell it not to open the web.

Score gate:

- Every post id in `posts.md` appears once in `scores.md`.
- Every `pass` cites a phrase that appears in that post's `verbatim`, `on_screen_text`, or `visual` line.
- Every metric number in `scores.md` or `findings.md` appears in `posts.md` or in `history/`. A computed number (baseline, ratio, engagement rate) shows its formula using those numbers. Scores on the 0 to 4 scale are not metric numbers.
- `findings.md` has 3 to 5 patterns, and each names at least 2 post ids. A single-post pattern is labelled `hunch`.

If the gate fails, send the same ledger back to `post-scorer` once with the failing rows. If it still fails, stop and show the user the bad rows.

## 5. History

`self` and `competitors` only. post-scorer updates `history/` as its last step. Check that:

- `self`: every post scored in this run has exactly one row in `history/self-performance.md`. A post seen in an earlier run is updated in place, not added twice.
- `competitors`: every post banded `viral` has one row in `history/competitor-wins.md`.
- `history/learnings.md` has 15 bullets or fewer, and every bullet changed in this run names this run folder.

If a check fails, send post-scorer back once with the failing rows.

## 6. Ideas

Skip if `--analyze-only`.

- `self` and `competitors`: delegate to `idea-planner` with the `planning-next-week-posts` skill. Tell it to read `brief.md`, `findings.md`, `scores.md`, and `history/`, and to write `next-week.md`.
- `ads`: delegate to `idea-planner` with the `planning-ad-ideas` skill. Tell it to read `brief.md` and the `pass` rows in `scores.md`, and to write `ideas.md`.

Tell it not to open the web and not to use `drop` rows.

Idea gate for `next-week.md`:

- 5 to 7 posts, each with a day, a platform, a format, a hook, and a `source` that is a pattern id, a post id, or `experiment`.
- At most 2 posts are `experiment`.
- No hook or caption repeats one from `history/ideas-log.md` in the last 4 weeks.
- No statistic that is absent from `brief.md` under `approved_claims`.

Idea gate for `ideas.md`: 6 to 10 ideas, each with one source post id, one format (`static` or `motion`), and one thing it changes, and no statistic that is absent from `approved_claims`.

## 7. Wrap-up

`wrap-up` mode only. It needs a `self` run, and uses a `competitors` run if the brief lists competitors.

1. Look in `runs/` for the newest `-self` folder and the newest `-competitors` folder from the last 7 days that each have `next-week.md`. For each one that is missing, run steps 2 to 6 in that mode first, in its own run folder. Skip `competitors` if the brief has none.
2. Create `runs/<YYYY-MM-DD-HHMM>-wrap-up/`.
3. Delegate to `report-builder`. Tell it the wrap-up folder, the `self` and `competitors` run folders to read, to read `brief.md` and `history/`, to follow the `building-wrap-up` skill, and not to open the web. If a Claude artifacts publishing tool is available in this session, publish the page yourself after the gate passes, as the skill's "Share it" section describes, since subagents may not have that tool.

Wrap-up gate, checked by you against `wrap-up.html`:

- The JSON inside `<script id="data" type="application/json">` parses, and the rest of the file matches `.claude/skills/building-wrap-up/template.html`.
- Every multiplier and view count in `top_posts` and `competitors.posts` appears in `scores.md`, `findings.md`, or `history/`.
- Every `url` is a post URL from the run ledgers, or null.

If the gate fails, send report-builder back once with the failing lines.

Tell the user the full path to `wrap-up.html`, the artifact link if you published one, and that they can share it from the artifact's Share menu on claude.ai.

## 8. Recap

Reply with the run folder, the post count, the top 3 findings in one line each, and the titles of next week's posts or of the ad ideas. In `wrap-up` mode, add the path to `wrap-up.html` and its title sentence. Do not paste the posts. Do not offer to publish, post, boost, or render anything. That is outside this loop.
