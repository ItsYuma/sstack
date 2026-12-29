---
name: blog-writing
description: "Write human, opinionated blog posts, articles, essays, and launch posts. Use when drafting, outlining, or rewriting articles, Substack posts, X articles, engineering blogs, or product announcements."
---

# Blog writing

Write like a sharp human who actually built, observed, or lived the thing—not like a content marketer or a docs generator.

## Workflow

Follow these four stages in order. Skip Stage 1 only when the user already supplied rich raw material (notes, transcript, code, or a full brain-dump).

### 1. Extract before drafting

An LLM cannot invent lived experience, real opinions, or genuine taste. Before writing prose, ask 4–5 tight questions (or mine the user's notes/repo) to get:

- **The core claim:** What is the one thing the reader should think differently about after reading?
- **The origin:** What happened, broke, surprised you, or annoyed you into writing this?
- **The proof:** Concrete examples, numbers, code snippets, prompts, or artifacts you actually have.
- **The audience & mode:** Who is reading this, and which mode below fits best?
- **The contrarian edge:** What common advice or default assumption do you disagree with?

**Hard rule:** Never fabricate personal anecdotes, fake benchmarks, or invented quotes. If a concrete detail is missing, ask or leave a clear `[TODO: insert your example]` marker.

### 2. Pick one mode

Choose the mode that matches the piece, then read **only** that mode's reference file plus `references/voice.md`:

- **Editorial guide** (`references/modes/editorial-guide.md`) — *Default.* Calm, third-person conceptual article for a broad audience. Clear mental models, tiny illustrative examples, practical tips.
- **Builder deep-dive** (`references/modes/builder-deep-dive.md`) — First-person, hands-on walkthrough of how you actually build. Real workflows, prompts, tools, and sharp tradeoffs.
- **Short insight** (`references/modes/short-insight.md`) — 1–3 minute personal essay. One realization, candid voice, 1–2 sticky analogies, punchy ending.
- **Manifesto / launch** (`references/modes/manifesto.md`) — Product launch or vision post. Universal human tension, rhythmic prose, product reveal near the end.
- **Teardown / postmortem** (`references/modes/teardown.md`) — Evidence-first investigation of how a system works or how a bug was hunted down.

### 3. Lock the hook and spine

Before writing the full draft, present:

1. **The opening 2–3 sentences** (the hook).
2. **The spine:** 4–6 bullets, one sentence per section, showing the arc from hook to landing.

Wait for a quick nod or course-correction, unless the user explicitly asked for a full draft in one shot.

### 4. Draft, unslop, and check cadence

1. Write the full draft following the selected mode and `references/voice.md`.
2. Run the **`blog-unslop`** skill on the finished draft to strip AI tells while protecting voice.
3. Do a **read-aloud pass**: cut any sentence you stumble over, vary consecutive sentence lengths, and trim the intro if the real opening starts in paragraph two.
4. Propose **3–5 concrete titles** (clear and memorable, never clickbait).

## Universal craft rules

These apply across every mode:

- **Start in the tension.** Open with a confession, a concrete scene, a sharp claim, or a relatable friction. Never warm up with "In today's fast-paced world…" or "In this post, we will explore…".
- **Earn every paragraph.** Each section should advance the argument, show an example, or shift the reader's frame. Cut throat-clearing transitions.
- **Use concrete nouns and verbs.** Prefer what actually happened over abstract summaries. Show a 5-line example instead of describing it for two paragraphs.
- **One or two sticky analogies beat ten weak ones.** Pick an image that does real explanatory work and let it carry the concept.
- **Vary sentence rhythm.** Follow a longer, momentum-building sentence with a short blunt one. Intentional fragments are fine when they land a beat.
- **Hold a real point of view.** Say what you recommend and what you recommend against—and why. Hedging every claim into neutrality makes writing forgettable.
- **Stop when the point lands.** End on a concrete image, a sharp takeaway, or a resonant closing line. Never tack on an "In conclusion" recap paragraph.
