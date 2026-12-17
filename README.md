# Your social media wrap-up, built by your own Claude

**Claude reads your TikTok and YouTube posts live in your own Chrome, finds what beat your usual views, checks where your competitors went viral, and gives you one interactive wrap-up page you can share.**

<p align="center"><a href="media/wrap-up-demo.mp4"><img src="media/wrap-up-demo.gif" width="400" alt="Claude scouting a TikTok grid, then clicking through the wrap-up dashboard"></a></p>

## Install

You need [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) (terminal or desktop app) and the [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) extension, signed into the same claude.ai account.

### Claude desktop app

1. Open the plugins page: click **+** next to the prompt box, then **Add plugins** (or **Customize → Plugins** in the sidebar).
2. Click **Add marketplace**, then **GitHub**.
3. Search for `Rams901/claude-skills-social-media` and add it.
4. Find the **social** plugin in that marketplace and click **Install**.

### Claude Code in the terminal (inside a session)

```
/plugin marketplace add Rams901/claude-skills-social-media
/plugin install social@social-wrap-up
```

### From your shell (one line)

```bash
# installs the plugin, then opens Claude Code with Chrome turned on
claude plugin install social --marketplace Rams901/claude-skills-social-media && claude --chrome
```

The terminal and the desktop app share plugin settings, so installing in one makes it show up in the other.

## Run it

### In the Claude desktop app

1. Open the **Code** tab and pick the folder you want the wrap-up saved in.
2. Make sure Chrome is connected: type `/chrome` in the chat if it isn't.
3. Type `/social:wrap-up` and send it, or just write it in plain words, for example:

```
Make my 2026 social media wrap-up
```

### In the terminal

Start Claude Code with Chrome (`claude --chrome`), then type `/social:wrap-up` or the same plain sentence.

On the first run, Claude only needs your TikTok or YouTube handle. You can give it your product and competitors yourself, or let it fill them in: it reads your bio and recent posts, searches TikTok and YouTube for accounts like yours, and shows you the draft to confirm. It saves the result to `brief.md` in that folder. Add `--skip-competitors` to skip the competitor check.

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

1. **Scout:** several subagents run at once, one per account, each in its own Chrome tab, copying captions and view counts exactly as shown.
2. **Score:** your posts and your competitors' are scored at the same time. Each post is compared to that account's usual views. Every judgment quotes the post, and every number shows its formula.
3. **Plan:** next week's posts, each tied to the evidence behind it.
4. **Build:** everything goes into the wrap-up page.

It also remembers between runs. `history/` keeps your post results, competitor wins and learnings, so the next wrap-up builds on the last one.

## What it won't do

- No scrapers and no APIs. It only reads what your logged-in browser shows.
- It never posts, likes, follows, comments or spends money.
- It never types passwords. If a site asks you to log in, it stops and you log in yourself.
- No made-up numbers. Everything on the page was read on screen.
