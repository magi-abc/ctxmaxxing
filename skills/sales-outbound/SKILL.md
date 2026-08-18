---
name: sales-outbound
description: Assemble a one-shot prompt for account research and a personalized outbound message that reads like you did the homework. Use when asked to research a prospect account or draft cold outreach to a specific person.
---

# Sales Outbound

Build ONE prompt containing the five slots below, in order, then run the Ask. One account per prompt — batching accounts into one prompt is how outbound gets generic.

## Slots

| # | Slot | Contains | Fill share |
|---|---|---|---|
| 1 | **Our wedge** | What we sell, in one paragraph, plus the 1–2 win reasons from deals like this one. | ~10% |
| 2 | **Account facts** | The prospect company: what they do, size, stack/tools if visible, recent events (funding, launches, hires). Facts with dates, not vibes. | ~30% |
| 3 | **The person** | The individual: role, what they own, anything they've written or said publicly. | ~20% |
| 4 | **Trigger hypothesis** | Why *now* — the observable event or signal suggesting they have the problem this quarter. | ~20% |
| 5 | **Proof & constraints** | One relevant customer story with a number in it; voice rules and channel (email/DM) limits. | ~20% |

## Sources

- Slot 1: `PERSONAL.md → Company, Competition` (win reasons).
- Slot 2: company site, careers page (open roles reveal priorities), press, funding databases. Date every fact.
- Slot 3: LinkedIn/X/blog posts, talks, podcasts. Quote them exactly — misquoting is fatal.
- Slot 4: derived from slots 2–3, but written as an explicit, falsifiable sentence: "They just did X, which usually creates problem Y."
- Slot 5: `PERSONAL.md → Customers` for the story; `Constraints` for voice.

## Assembly

1 → 5: wedge first so all research is read through "does this make them a fit", person after account (role context needs company context), trigger hypothesis *stated explicitly* before the ask — if you can't write slot 4, the account isn't ready for outbound and the correct output is "no send".

## Ask

> Write one opening message (under 120 words) and one follow-up (under 60). The opener must earn the read in the first sentence using slot 4 — never "I hope this finds you well", never our product name before their problem. Mention the slot 5 proof only if it fits naturally. If the trigger hypothesis is weak, say "NO SEND" and state what signal to wait for instead.

## Assemble & Run

Shares are proportions of the assembled prompt. This skill rarely approaches the fill target (≈50% of the window — see repo README): an outbound prompt earns depth in slot 2 research, not breadth. Padding to fill the window is exactly the amateur move.

Write the prompt to `out/sales-outbound.prompt.md` (slots in order, Ask last), report per-slot token counts, then run one-shot in a clean window:

```bash
claude -p < out/sales-outbound.prompt.md
```

## Expertise Notes

- **Personalization is not "I saw your post."** It's demonstrating you understood their situation well enough to name the problem before they do. Slot 4 is the whole game.
- **Open roles are the most underrated research source.** A careers page says what a company is struggling with more honestly than its blog.
- **The NO SEND path is a feature.** Experts kill more outbound than they send; a skill that always produces a message is a spam generator with extra steps.
- **One number beats three adjectives** in the proof story. "Cut onboarding from 6 weeks to 9 days" outsells any paragraph of enthusiasm.
