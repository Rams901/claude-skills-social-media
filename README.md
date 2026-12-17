# Social media research loop for Claude Code

**Claude reads your TikTok and YouTube posts live in your own Chrome, scores them against your usual views, and plans next week's posts.** It can also check where your competitors went viral and plan posts that borrow the structure. It never posts.

<p align="center"><a href="media/demo.mp4"><img src="media/demo.gif" width="420" alt="The loop running: scouting a TikTok grid, scoring a 4.8x post, checking a competitor, planning next week"></a></p>

## Quick start

You need [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) and the [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) extension, signed into the same claude.ai account.

```bash
git clone https://github.com/Rams901/claude-skills-social-media && cd claude-skills-social-media && claude --chrome
```

Then, inside Claude Code:

```
/running-ads-loop self
```

On the first run, Claude asks for your product, your handles and your competitors, and saves them to `brief.md`. You can also copy `brief.example.md` to `brief.md` and fill it in yourself.

**Already have a project?** Copy the `.claude/` folder into it, then run `claude --chrome` there.

## What it does

| Command | What you get |
|---|---|
| `/running-ads-loop self` | Reads your own TikTok and YouTube posts, compares each one to your usual views, finds 3 to 5 patterns behind what worked, and plans 5 to 7 posts for next week. |
| `/running-ads-loop competitors` | Finds competitor posts that got 3x or more their usual views, checks how well each fits your product, and plans adapted posts. It takes the structure, never the wording or footage. |
| `/running-ads-loop ads` | Ad ideas from TikTok search, TikTok Creative Center, YouTube, X or Meta Ad Library. |

Add a focus after the mode, such as a competitor name (`/running-ads-loop competitors HighLevel`), or `--analyze-only` to stop before planning.

## How it works

<p align="center"><img src="media/how-it-works.png" width="560" alt="Brief, Scout, Score, Plan"></p>

1. **Brief:** your product, who it's for, your handles and competitors (`brief.md`).
2. **Scout:** the `post-scout` subagent (Sonnet) opens each account in Chrome and copies captions and view counts exactly as shown.
3. **Score:** `post-scorer` (Opus) compares every post to the account's median views and rates hook, fit and proof. Each judgment quotes the post, and each number shows its formula.
4. **Plan:** `idea-planner` (Opus) writes next week's posts. Each one has a day, platform, hook, beats and the evidence behind it.

It also remembers between runs. `history/` keeps a row per post, competitor wins, up to 15 learnings and past plans, so the next run builds on the last one and doesn't repeat a hook.

Each run writes a folder under `runs/`: `posts.md`, `scores.md`, `findings.md`, and `next-week.md` or `ideas.md`.

## What it won't do

- No scrapers and no ad APIs. It only reads what your logged-in browser shows.
- It never posts, likes, follows, comments or spends money.
- It never types passwords. If a site asks you to log in, it stops and you log in yourself.
- No made-up numbers. Claims only appear if you list them under `approved_claims` in the brief.

## Files

```
.claude/
  skills/   running-ads-loop · fetching-posts · scoring-posts · planning-next-week-posts · planning-ad-ideas
  agents/   post-scout · post-scorer · idea-planner
CLAUDE.md          rules for the loop
brief.example.md   copy to brief.md
```

Use Opus for the main session. Chrome has to be turned on by you, with `claude --chrome` or `/chrome`.
