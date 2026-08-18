---
name: recruiting-screen
description: Assemble a one-shot prompt for writing a job description or screening candidates the way a hiring manager who knows the team would. Use when asked to draft a JD, review resumes, or rank candidates for a specific role.
---

# Recruiting Screen

Build ONE prompt containing the five slots below, in order, then run the Ask that matches the task (JD writing or candidate screening).

## Slots

| # | Slot | Contains | Fill share |
|---|---|---|---|
| 1 | **The actual need** | The 2–3 problems this hire must solve in their first year — outcomes, not title words. | ~15% |
| 2 | **Team context** | Who they'd work with, current skill coverage and the gap, how the team ships. | ~15% |
| 3 | **Bar & anti-bar** | What "strong" looks like for this role here (with examples), and explicit disqualifiers. | ~25% |
| 4 | **Comp & logistics** | Range, location/remote policy, visa stance — the facts that filter. | ~10% |
| 5 | **Candidate material** | (Screening only) The resumes/portfolios, one per labeled subsection, verbatim. | ~35% |

## Sources

- Slots 1–2: the hiring manager's own words — interview them briefly if not provided; `PERSONAL.md → Company` for stage/size context.
- Slot 3: past hires who worked out and who didn't, and *why* — this is the slot where the expertise lives. Never fill it with a generic competency list.
- Slot 4: internal facts; do not guess ranges.
- Slot 5: provided documents via your document parser; keep original wording — phrasing is signal.

## Assembly

1 → 5 as numbered: need before team, bar before candidates (the model must know what "good" means *here* before reading a single resume), logistics before candidates so hard filters apply on first read. For screening more than ~5 candidates, run the same prompt in batches with identical slots 1–4 so scores stay comparable.

## Ask

- **JD**: "Write the JD for this role. Lead with the problems to solve (slot 1), not a responsibilities list. Every requirement must trace to slot 1 or 3 — cut anything that doesn't. Include the slot 4 facts plainly."
- **Screening**: "Score each candidate against slot 3 as strong-yes / yes / no / strong-no with the two decisive observations. Flag disqualifier hits explicitly. Rank the yeses; state what a 30-minute call should verify for each."

## Assemble & Run

Shares are proportions of the assembled prompt; the ceiling is the **fill target — ≈50% of the reasoning model's window** (see repo README). When over target, shrink the candidate batch (slot 5), never slots 1–4 — comparability depends on identical context.

Write the prompt to `out/recruiting-screen.prompt.md` (slots in order, Ask last), report per-slot token counts, then run one-shot in a clean window:

```bash
claude -p < out/recruiting-screen.prompt.md
```

## Expertise Notes

- **Title words are the enemy.** "Senior" means nothing; "has shipped X under constraint Y" means everything. If slot 1 reads like a title, re-interview the hiring manager.
- **The anti-bar does more work than the bar.** Disqualifiers ("job-hopped through 4 similar roles", "never operated without a platform team") cut screening time in half.
- **Requirements inflation is a slot 3 failure**: every "nice to have" you leave in costs real candidates. If it doesn't trace to the need, it goes.
- **Keep candidate text verbatim.** Summarizing resumes before screening launders away the phrasing signal (vagueness, ownership language) that experienced screeners actually read.
