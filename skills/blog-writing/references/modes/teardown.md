# Mode: Teardown / postmortem

An evidence-first technical story: how a system actually works under the hood, or how a gnarly bug/incident was diagnosed and fixed. The system or mystery is the protagonist.

## POV and tone

- **First-person ("I" / "we") or crisp third-person**, grounded in real evidence.
- Curious, investigative, honest about dead ends and wrong turns.
- Respect the reader's time: lead with the puzzle and the payoff, not chronological filler.

## Structure

1. **The puzzle or symptom:** Start with the concrete anomaly, surprising benchmark, or question—with real numbers or a tiny repro.
2. **What looked true (brief):** The plausible first hypothesis and why it turned out to be wrong. One or two dead ends build tension; don't log every grep.
3. **The "aha" root cause:** Show the exact mechanism with a minimal trace, diff, packet capture, or diagram. Make the reader *see* why it happened.
4. **The fix and proof:** What changed and the before/after measurement proving it worked.
5. **The transferable lesson:** One or two sharp takeaways that apply beyond this specific repo or incident.

## Craft checks

- Is the evidence real and specific (numbers, traces, minimal code) rather than hand-waved?
- Did you trim boring chronological steps so the investigation reads like a story?
- Does the ending leave the reader with a mental model they'll remember next time they debug something similar?
