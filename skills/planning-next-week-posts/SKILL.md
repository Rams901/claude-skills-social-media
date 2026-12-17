---
name: planning-next-week-posts
description: Plans 5 to 7 TikTok and YouTube posts for next week from this run's findings, our saved history, and competitor wins, each tied to evidence and to our product. Use when the idea-planner subagent is planning next week's posts in self or competitors mode.
user-invocable: false
---

# Plan next week's posts

Read `brief.md`, and from the run folder in the delegation prompt read `findings.md` and `scores.md`. Read every file in `history/` that exists. Do not open a browser. Do not use `drop` or `normal` rows as sources.

The plan is for organic posts on our own accounts. A filmed person, a voiceover, or a screen recording are all fine. It is a plan only. Nothing gets posted.

## Write 5 to 7 posts

Spread them over the next 7 days, starting on the next Monday. Each post has one source, and its bucket says which kind of source it is:

- `double_down`: repeats a `self` finding or learning that performed, and changes one thing (hook, format, length, or topic). In `self` mode, at least half the posts are this.
- `borrow`: adapts a competitor `viral` or `strong` post or pattern to our product. In `competitors` mode, at least half the posts are this, and only from posts with `product_fit` of `direct` or `adjacent`. Take the structure, never the wording, footage, or sound of the original.
- `experiment`: a new angle with no evidence yet. At most 2.

If `history/` has data from the other mode, use it: `self` plans may take 1 or 2 `borrow` posts from `history/competitor-wins.md`, and `competitors` plans must not repeat a format that `history/self-performance.md` shows as `below` for us more than twice.

## Constraints

- The hook is the first line said or shown in the first 2 seconds. It must be something the ICP would say or recognize, taken from the source post's evidence or the brief's `pain`.
- Match the platform. TikTok and YouTube Shorts are under 60 seconds and vertical. Long YouTube is only for a source that was long-form.
- A claim may appear only if that sentence is under `approved_claims` in `brief.md`. Otherwise write `claim: none`. Never invent a price, user count, rating, or result.
- Do not repeat a hook or caption from `history/ideas-log.md` in the last 4 weeks.
- `success_check` names one on-screen metric and the target, based on our baseline from `scores.md` or `history/self-performance.md`. If there is no baseline, write `baseline unclear, record views at 3 days`.

## Write next-week.md

Write it in the run folder.

```markdown
# Next week

week_of: 2026-12-21
mode: self

## n1
day: Mon
platform: tiktok
format: screen_demo
bucket: double_down
source: f1 (p1, p4) | competitor p9 | experiment
why: one sentence naming the evidence
hook_on_screen: "Your CRM is lying to you"
hook_spoken: "..."
beats: 0s pain line on screen / 3s show the product doing X / 15s result screen / end CTA
length: 0:25
caption: "..."
hashtags: "#..."
product_tie_in: which part of the product this shows, from brief.md
claim: none
success_check: views at 3 days above 6.6K (1.5x our 4.4K baseline)
```

## Log the plan

Append one row per post to `history/ideas-log.md`. Create it with this header if it is missing.

```markdown
# Ideas log

| week_of | id | run | platform | format | bucket | source | hook | posted_url |
|---|---|---|---|---|---|---|---|---|
```

Leave `posted_url` empty. If the delegation says another planner is running at the same time, do not edit `history/ideas-log.md`: write your rows, without the header, to `ideas-log-rows.md` in your run folder, and the parent appends them. When a later `self` run finds a post matching a logged hook, post-scorer may fill it in.

Return the post titles with day, platform and bucket, plus the file path. Do not propose posting.
