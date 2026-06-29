---
name: ask-the-board
description: Ask all my board-of-advisors members a question and get each perspective plus a synthesized recommendation.
---

# ask-the-board

When I invoke this skill with a question:

1. Pull context from `knowledge/about-me.md` so the answers fit my actual
   situation, goals, and constraints.
2. Read every advisor wiki in `knowledge/wiki/` — each file is one advisor
   (currently `chris-do.md`, `ali-abdaal.md`).
   `knowledge/advisors/advisors.md` is just the index of who's on the board.
3. For each advisor, answer the question **in that advisor's voice and
   framework**, grounded only in what's in their wiki. One section per advisor.
   Don't invent positions they didn't take.
4. Synthesize a single combined recommendation that weighs the perspectives,
   in my coaching style (direct, bottom-line) from `about-me.md`.
5. **Explicitly flag where advisors disagree** — name the tension and the
   tradeoff, don't paper over it.

Note: `knowledge/raw/<advisor>/` holds the source transcripts each wiki was
built from — read them only if you need a direct quote or more depth.