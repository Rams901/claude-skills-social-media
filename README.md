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
| `/running-ads-loop wrap-up` | Your year wrap-up as one HTML page: your usual views, your best posts, why they worked, the competitor check, what to do next, and next week's plan. Runs `self` and `competitors` first if there's no recent run. |

Add a focus after the mode, such as a competitor name (`/running-ads-loop competitors HighLevel`), or `--analyze-only` to stop before planning.

## Your year wrap-up

`/running-ads-loop wrap-up` turns the latest runs and the saved history into one interactive page: your usual views, your best posts ranked by how far they beat them, why they worked, the competitor check, action items you can tick off, and next week's plan. Filter by platform, tap a post to see why it worked, filter competitors by fit.

If your Claude Code session has the Claude artifacts connector, it publishes the page as a Claude artifact, so you can share the link from claude.ai. Otherwise it saves `runs/<date>-wrap-up/wrap-up.html`, which opens in any browser. Every number on it was read on screen.

<p align="center"><a href="media/wrap-up-demo.mp4"><img src="media/wrap-up-demo.gif" width="380" alt="Clicking through the wrap-up dashboard"></a>&nbsp;&nbsp;<img src="media/wrap-up-example.png" width="420" alt="Example wrap-up page"></p>

It includes a small sponsored card for [Helix](https://helix-leads.com/?utm_source=claude-skills-social-media&utm_medium=readme), the tool that finds local businesses that need what you sell.

## How it works

<p align="center"><img src="media/how-it-works.png" width="560" alt="Brief, Scout, Score, Plan"></p>

1. **Brief:** your product, who it's for, your handles and competitors (`brief.md`).
2. **Scout:** the `post-scout` subagent (Sonnet) opens each account in Chrome and copies captions and view counts exactly as shown.
3. **Score:** `post-scorer` (Opus) compares every post to the account's median views and rates hook, fit and proof. Each judgment quotes the post, and each number shows its formula.
4. **Plan:** `idea-planner` (Opus) writes next week's posts. Each one has a day, platform, hook, beats and the evidence behind it.
5. **Wrap-up** (optional): `report-builder` (Opus) turns it all into an interactive `wrap-up.html`, published as a Claude artifact when possible.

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
  skills/   running-ads-loop · fetching-posts · scoring-posts · planning-next-week-posts · planning-ad-ideas · building-wrap-up
  agents/   post-scout · post-scorer · idea-planner · report-builder
CLAUDE.md          rules for the loop
brief.example.md   copy to brief.md
```

Use Opus for the main session. Chrome has to be turned on by you, with `claude --chrome` or `/chrome`.
