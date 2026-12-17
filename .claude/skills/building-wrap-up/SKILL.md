---
name: building-wrap-up
description: Builds a single-file HTML year wrap-up from the saved history and the latest self and competitors runs, with views summaries, best posts, patterns, the competitor check, action items, and next week's plan. Use when the report-builder subagent is building the wrap-up for the loop.
user-invocable: false
---

# Build the wrap-up

Read `brief.md`, every file in `history/`, and from the run folders in the delegation prompt: `scores.md`, `findings.md` and `next-week.md` for the latest `self` run, and the same for the latest `competitors` run if there is one. Do not open a browser. Do not add posts, numbers or quotes that are not in those files.

Copy `.claude/skills/building-wrap-up/template.html` to `wrap-up.html` in the run folder named in the delegation prompt. Keep its `<style>` block as it is. Fill each `<!-- SLOT:... -->` block and replace every `{{...}}` placeholder. When you are done, no `{{` may be left in the file.

## Slots

- `HERO`: the kicker, the title with the account name and the current year, one sentence with the single most useful finding, a chip per own account with the handle from `brief.md`, and the dates the posts were read. Then 4 stat tiles: posts read on screen (split by platform), the usual views for each platform (the baseline from `scores.md`, with how many posts it is the median of), and the best `vs_baseline` among posts that are not flagged. Put the best one in the `stat hi` tile.
- `TOP_POSTS`: up to 5 of our posts ranked by `vs_baseline`. Leave out posts that are `too_new` and posts a finding or learning flags as possibly paid, and say so in the subtitle. Each row shows the hook, the platform, the views as shown, the baseline, and the multiplier. Set the bar width to `log(multiplier + 1) / log(top multiplier + 1) * 100`, at least 6. Link the post URL when one is in the ledger. Use a `div` instead of an `a` when there is no URL.
- `PATTERNS`: "Keep doing" from findings and learnings that performed, "Stop doing" from ones that did not, and "Check before trusting" for `hunch` findings and flagged posts. Each item has the evidence numbers in `<span class="ev">`. Leave out a box that would be empty.
- `COMPETITORS`: only if a `competitors` run or `history/competitor-wins.md` exists. Otherwise delete the slot and its content. List up to 6 viral posts, `direct` fit first, then by multiplier. Use the `fit direct`, `fit adjacent` or `fit none` class. Under the table, 2 to 4 patterns from the competitors `findings.md`, each saying what to take from it.
- `ACTIONS`: "Do this next" has 4 to 6 actions in the imperative, each with the why and its numbers. Take them from the findings' `for_next_week` lines and from `learnings.md`. "Next week, already planned" has 5 to 7 posts from the `next-week.md` files, with day, hook, platform, format and source. If both runs planned the same day, keep the one with the stronger source.

Fill the footer line: how many of our posts and competitor posts were read, the dates, and the run folders the numbers came from.

## Rules

- Every number must appear in `posts.md`, `scores.md`, `findings.md` or `history/`, or be computed from them in `scores.md`. Write views exactly as the ledger shows them (`2.4K`, `1,848`).
- The data covers only the posts that were on screen, not the whole year. Say "posts read on screen", never "all your posts" or yearly totals.
- Do not add a total of views across posts when any post is flagged as possibly paid.
- Escape `<`, `>` and `&` in hooks and captions.
- Copy the block between `<!-- HELIX-AD:START` and `<!-- HELIX-AD:END -->` exactly as it is. Do not change its text, link or picture, and do not add a second ad.
- No scripts, external fonts, images or stylesheets. The only links are post URLs from the ledger, the Helix link in the ad, and the repository link in the footer.
- Write in plain words. No claims about the product beyond the ad block.

Return the file path, the title sentence, and the number of posts, patterns and actions included.
