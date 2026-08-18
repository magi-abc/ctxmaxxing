---
name: marketing-insight
description: Assemble a one-shot prompt that extracts marketing insight for a specific company the way a senior strategist would. Use when asked for marketing analysis, positioning review, campaign ideas, or growth moves grounded in a company's actual situation.
---

# Marketing Insight

Build ONE prompt containing the six slots below, in the given order, then run the Ask. Do not answer from general knowledge — the value is in the assembly.

## Slots

| # | Slot | Contains | Fill share |
|---|---|---|---|
| 1 | **Positioning** | What the company claims: who it's for, what it replaces, why it wins. Verbatim excerpts, not your summary — the wording itself is evidence. | ~15% |
| 2 | **ICP & segments** | Who actually buys, in concrete terms (role, size, industry), plus verbatim customer quotes. | ~20% |
| 3 | **Competitive set** | 3–5 competitors, each with *why we lose to them* and *why we win against them* — in the buyer's words. Never just a name list. | ~20% |
| 4 | **Channel & funnel performance** | What's working and what isn't, as numbers with denominators (rates, not totals). Compact tables beat prose. | ~25% |
| 5 | **Recent moves** | Last two quarters: launches, campaigns, pricing changes — theirs and key competitors'. | ~10% |
| 6 | **Constraints** | Budget reality, brand voice, hard no's, what was already tried. | ~10% |

Shares are proportions of the assembled prompt. The **fill target — ≈50% of the reasoning model's window** (see repo README) — is the ceiling: with a rich corpus at a 1M window that's a ~500K-token prompt (slot 4 alone a ~125K block); a thin corpus doesn't need to reach it. When over target, cut from slots 4–5 first, never from 6.

## Sources

- Slot 1: company homepage, /pricing, /about — quote them verbatim. `PERSONAL.md → Company`.
- Slot 2: `PERSONAL.md → Customers` first (quotes, churn reasons); case studies second.
- Slot 3: `PERSONAL.md → Competition` for the win/loss reasons; competitor pricing pages and review sites (G2, app stores) for their claimed positioning.
- Slot 4: analytics/ad exports the user provides. If none exist, ask the user for their top-of-head numbers — a rough denominator beats an empty slot.
- Slot 5: company blog/changelog/social; competitor equivalents.
- Slot 6: `PERSONAL.md → Constraints, History`. Never skip — this slot is what makes the answer executable.

## Assembly

Order is 1 → 6 as numbered, because:

- Stable identity facts (1, 2) come first — everything downstream is read against them.
- The competitive set (3) sits directly after positioning so the model reads claims against counter-claims.
- Performance numbers (4) come after strategy so they're interpreted, not just described.
- Constraints (6) go **last, immediately before the Ask** — the nearest context binds the answer hardest.

Label every slot with a markdown heading. Excerpts stay verbatim inside quote blocks; only slot 4 is condensed (into a table).

## Ask

End the prompt with exactly this shape:

> Given all of the above, identify the **3 highest-leverage marketing moves** for the next quarter. For each: (a) the insight it exploits, citing the slot it came from; (b) the move, concrete enough to start Monday; (c) the impact pathway (which number in slot 4 it should move, and why); (d) the cheapest test that could falsify it in 2 weeks. Respect every constraint in slot 6; do not propose anything already tried.

## Assemble & Run

Write the assembled prompt to `out/marketing-insight.prompt.md` — each slot under its numbered heading, the Ask last. Report per-slot token counts against the shares above. Then reason in a clean window, one-shot:

```bash
claude -p < out/marketing-insight.prompt.md
```

Assembly happens here, agentically. Reasoning happens there, one-shot — the reasoning window never sees the workshop.

## Expertise Notes

- **The amateur mistake is dumping the whole website.** Positioning is three pages (home, pricing, about), not fifty. More pages dilute the signal the wording carries.
- **A competitor list without loss reasons is decoration.** "Who do we lose to, and what did the buyer say" is the single highest-value sentence in the prompt.
- **Totals lie; rates inform.** 10,000 visitors means nothing without the conversion denominator. If a number arrives without a denominator, chase the denominator, not more numbers.
- **"Give me a marketing strategy" is not an ask.** Decision-sized asks (3 moves, next quarter, falsifiable) force the model to spend its capacity on judgment instead of structure.
- **Constraints are the difference between insight and content.** Without slot 6 you get plausible generic advice; with it you get advice that survives contact with your budget and your legal team.
