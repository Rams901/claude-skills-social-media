# Social research loop

This repo is a Claude Code research loop for our TikTok and YouTube accounts, our competitors, and ad ideas. Procedures live in skills. Do not copy them here.

The user starts the loop with `/running-ads-loop self`, `/running-ads-loop competitors`, `/running-ads-loop ads`, or `/running-ads-loop wrap-up`. Fetching, scoring, planning, and the wrap-up page are done by the `post-scout`, `post-scorer`, `idea-planner`, and `report-builder` subagents. Wait for each one to finish, check its gate, then start the next.

`history/` is the loop's memory. post-scorer updates it after each `self` or `competitors` run, and every later run reads it. Do not edit it by hand during a run.

This repo cannot turn on Chrome. The user starts Claude Code with `claude --chrome`, or enables Chrome with `/chrome`.

Read pages. Score only what was on screen. Do not publish or post, spend money, send messages, follow or like, or type passwords. The loop stops at a plan.
