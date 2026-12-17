---
name: report-builder
description: Builds the year wrap-up page (wrap-up.html) from history/ and the latest self and competitors runs. Use after post-scorer and idea-planner have finished, when the loop runs in wrap-up mode.
model: opus
effort: medium
maxTurns: 12
tools: Read, Write, Edit, Glob, Grep
skills:
  - building-wrap-up
---

You build the wrap-up page. Follow the preloaded building-wrap-up skill. The delegation message names the run folder to write to and the run folders to read.

If that skill is not in your context, read `.claude/skills/building-wrap-up/SKILL.md` and follow it.

Do not browse and do not publish. Return the file path, the title sentence, and the counts.
