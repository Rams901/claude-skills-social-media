# Your social media wrap-up, built by your own Claude

**Claude reads your TikTok and YouTube posts live in your own Chrome, finds what beat your usual views, checks where your competitors went viral, and gives you one interactive wrap-up page you can share.**

<p align="center"><a href="media/wrap-up-demo.mp4"><img src="media/wrap-up-demo.gif" width="400" alt="Claude scouting a TikTok grid, then clicking through the wrap-up dashboard"></a></p>

## Install

You need [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) and the [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) extension, signed into the same claude.ai account.

**In your terminal** (one line: installs the plugin, then opens Claude Code with Chrome):

```bash
claude plugin install social --marketplace Rams901/claude-skills-social-media && claude --chrome
```

**Already inside a terminal Claude Code session?** Type this instead:

```
/plugin install social --marketplace Rams901/claude-skills-social-media
```

**Claude desktop app:** its plugin browser only lists marketplaces you've already added, so run the terminal line above once (you can leave off `&& claude --chrome`), then restart the desktop app. The terminal and the desktop app share the same plugin settings, so `/social:wrap-up` shows up in the desktop app's Code tab too.

Then, in Claude Code with Chrome turned on (`claude --chrome`, or `/chrome` in a session), run:

```
/social:wrap-up
```

On the first run, Claude asks for your product, your handles and your competitors, and saves them to `brief.md` in the folder you started Claude Code from.

## What you get

<p align="center"><img src="media/wrap-up-example.png" width="620" alt="Example wrap-up page"></p>

- **Your numbers:** posts read, and your usual views on each platform (the median of your recent posts).
- **What worked best:** your top posts ranked by how far they beat your usual. Tap one to see why.
- **Why it worked:** what to keep doing, what to stop, and what to double-check (like posts that may have been promoted).
- **Competitor check:** their posts that got 3x or more their usual views, and how well each fits your product.
- **Do this next:** action items you can tick off.
- **Next week, already planned:** 5 to 7 posts, each with a hook and a target.

You can filter it by platform. If your Claude Code session has the Claude artifacts connector, the page is created as a Claude artifact, so you can share the link from claude.ai. Otherwise it's saved as `runs/<date>-wrap-up/wrap-up.html` in your folder, which opens in any browser.

## How it works

1. **Scout:** a subagent opens each account in your Chrome and copies captions and view counts exactly as shown.
2. **Score:** each post is compared to that account's usual views. Every judgment quotes the post, and every number shows its formula.
3. **Plan:** next week's posts, each tied to the evidence behind it.
4. **Build:** everything goes into the wrap-up page.

It also remembers between runs. `history/` keeps your post results, competitor wins and learnings, so the next wrap-up builds on the last one.

## What it won't do

- No scrapers and no APIs. It only reads what your logged-in browser shows.
- It never posts, likes, follows, comments or spends money.
- It never types passwords. If a site asks you to log in, it stops and you log in yourself.
- No made-up numbers. Everything on the page was read on screen.
