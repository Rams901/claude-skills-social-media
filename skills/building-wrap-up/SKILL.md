---
name: building-wrap-up
description: Builds an interactive year wrap-up page from the saved history and the latest self and competitors runs, with views summaries, best posts, patterns, the competitor check, action items, and next week's plan, and publishes it as a Claude artifact when that tool is available. Use when the report-builder subagent is building the wrap-up for the loop.
user-invocable: false
---

# Build the wrap-up

Read `brief.md`, every file in `history/`, and from the run folders in the delegation prompt: `scores.md`, `findings.md` and `next-week.md` for the latest `self` run, and the same for the latest `competitors` run if there is one. Do not open a browser. Do not add posts, numbers or quotes that are not in those files.

Copy `${CLAUDE_PLUGIN_ROOT}/skills/building-wrap-up/template.html` to `wrap-up.html` in the run folder named in the delegation prompt. Change only the JSON inside `<script id="data" type="application/json">`. The page draws everything from it. Leave the styles, the other script, and the Helix block as they are.

## The JSON

```json
{
  "year": 2026,
  "account_name": "first name or brand from brief.md",
  "headline": "one sentence with the single most useful finding",
  "read_dates": "17 Dec 2026",
  "accounts": [
    {"platform": "tiktok", "handle": "@handle", "usual": "381.5", "usual_of": 20, "posts_read": 25}
  ],
  "top_posts": [
    {"platform": "tiktok", "hook": "...", "url": "https://... or null", "views": "1,848", "usual": "381.5", "multiplier": 4.8, "why": "one or two sentences with numbers"}
  ],
  "keep":  [{"text": "pattern", "evidence": "numbers"}],
  "stop":  [{"text": "pattern", "evidence": "numbers"}],
  "check": [{"text": "hunch or flagged post", "evidence": "numbers"}],
  "competitors": {
    "summary": "one sentence",
    "posts": [{"name": "Competitor", "platform": "youtube_shorts", "hook": "...", "url": "...", "views": "1.6M", "multiplier": "1,454.5", "fit": "direct"}],
    "patterns": [{"name": "pattern", "take": "what to take from it, with numbers"}]
  },
  "actions": [{"text": "imperative action", "why": "why, with numbers"}],
  "next_week": {"week_of": "21 Dec", "posts": [{"day": "Tue", "hook": "...", "platform": "TikTok + Shorts", "format": "skit", "source": "from your 4.8x post", "success": "the success_check line"}]},
  "sources": "Based on N of your posts and M competitor posts read on screen in your Chrome on DATE. Views are exactly as shown on the page. Numbers come from RUN FOLDERS and history/."
}
```

- `platform` is `tiktok`, `youtube_shorts` or `youtube`.
- `accounts`: one per own account and platform. `usual` is the baseline from `scores.md`, `usual_of` is how many grid posts it is the median of.
- `top_posts`: 5 to 10 of our posts with the highest `vs_baseline`, at least 3 per platform when there are that many. Leave out posts that are `too_new` and posts a finding or learning flags as possibly paid, and list those under `check`. `multiplier` is a number. The page ranks and filters them.
- `keep` and `stop`: from findings and learnings that did or did not perform, 2 to 4 each. `check`: `hunch` findings and flagged posts. An empty list hides its box.
- `competitors`: only if a `competitors` run or `history/competitor-wins.md` exists. Otherwise `{"summary": "", "posts": [], "patterns": []}`, which hides the section. Up to 8 viral posts, `direct` fit first, then by multiplier. `fit` is `direct`, `adjacent` or `none`. 2 to 4 patterns from the competitors `findings.md`.
- `actions`: 4 to 6, from the findings' `for_next_week` lines and `learnings.md`.
- `next_week`: 5 to 7 posts from the `next-week.md` files. If both runs planned the same day, keep the one with the stronger source.

## Rules

- Every number must appear in `posts.md`, `scores.md`, `findings.md` or `history/`, or be computed from them in `scores.md`. Write views exactly as the ledger shows them (`2.4K`, `1,848`).
- The data covers only the posts that were on screen, not the whole year. Say "posts read on screen", never "all your posts" or yearly totals.
- The JSON must parse. Write `<\/` instead of `</` inside strings.
- Keep the block between `<!-- HELIX-AD:START` and `<!-- HELIX-AD:END -->` exactly as it is, and do not add a second ad.
- Write in plain words. No claims about the product beyond the Helix block.

## Share it

If a tool that publishes Claude artifacts is available in this session (for example `publish_files` or `publish_version` from the Claude artifacts connector), publish `wrap-up.html` as a new artifact titled "<account_name>'s <year> social wrap-up" and return its link. It starts private. Tell the user they can share it from the artifact's Share menu on claude.ai to post the link on social media. If no such tool is available, return the file path and say it opens in any browser.

Return the file path, the artifact link if any, the headline, and the number of posts, patterns and actions included.
