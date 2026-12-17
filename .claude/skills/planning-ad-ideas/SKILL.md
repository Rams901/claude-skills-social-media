---
name: planning-ad-ideas
description: Writes 6 to 10 grounded static or motion ad ideas from posts that scored pass. Use when the idea-planner subagent is planning ads for the ads loop.
user-invocable: false
---

# Plan ad ideas

Read `brief.md` and the scores file from the delegation prompt. Use `pass` rows only. If there are fewer than 4 passes, also use `review` rows and mark those ideas `speculative`. Do not open a browser. Do not use `drop` rows.

Write 6 to 10 ideas. Stop at 10. Each idea borrows from one source post and changes one thing: hook, proof, format, or ICP angle. Do not remix several posts into one idea.

## Constraints

- Format is `static` or `motion`. Both are designed frames, not a filmed person and not an AI avatar.
- `static`: one HTML frame, headline, product screenshot or simple 3D phone, logo, CTA.
- `motion`: a short HyperFrames sequence. Say what is on screen at 0s, 2s, and the end card.
- The headline ladder has a short line (4 words or fewer) and a medium line (5 to 7 words).
- A claim may appear only if that sentence is under `approved_claims` in `brief.md`. Otherwise write `claim: none`.
- Do not invent a price, user count, rating, or result.
- The first line of the idea must be something the ICP would say or recognize, taken from the source post's evidence or the brief's `pain`.

Spread the set. At least 3 ideas must differ in `angle`. At least 2 must be `motion` and 2 `static`. Label each idea `adjacent` or `experiment`. Use `adjacent` when it keeps the source post's angle and changes one variable. Use `experiment` when the angle is new.

Write `ideas.md` beside the scores file:

```markdown
# Ideas

## i1
source_post: p1
bucket: adjacent
angle:
format: static
changes: hook
spoken_or_headline_pain: "phrase the ICP would recognize"
headline_short:
headline_medium:
visual:
motion_beats: none
claim: none
cta:
hypothesis: If we lead with this pain, the ICP will stop because ...
```

For `static`, set `motion_beats` to `none`. For `motion`, `visual` is the opening frame and `motion_beats` is the 0s / 2s / end-card line.

Return the idea titles, their source post ids, and the file path. Do not propose publishing.
