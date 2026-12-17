# Social media wrap-up

This repo builds a year wrap-up of our TikTok and YouTube accounts and our competitors. Procedures live in skills. Do not copy them here.

The user starts it with `/social-wrap-up`. Fetching, scoring, planning, and the page are done by the `post-scout`, `post-scorer`, `idea-planner`, and `report-builder` subagents. Wait for each one to finish, check its gate, then start the next.

`history/` is the memory between runs. post-scorer updates it after each `self` or `competitors` run, and every later run reads it. Do not edit it by hand during a run.

This repo cannot turn on Chrome. The user starts Claude Code with `claude --chrome`, or enables Chrome with `/chrome`.

Read pages. Score only what was on screen. Do not publish or post to social media, spend money, send messages, follow or like, or type passwords.
