# ctxmaxxing

> **Stop building RAG pipelines. Write a context skill.**

Retrieval is not a search problem. It is a context-window construction problem, and building a context window well takes domain expertise.

Give the same model and the same documents to a senior marketing strategist and to a generic RAG pipeline, and ask for marketing insight. The strategist knows *what* belongs in the prompt (positioning, ICP, competitive set, channel performance), *where* each piece comes from, and *in what order* it should sit so the model reads numbers against strategy instead of guessing. The pipeline knows cosine similarity.

A context skill encodes that expertise as a file your agent can follow. There is no runtime and no vector database to stand up. Copy the skill, follow it, and you get an expert-shaped one-shot prompt.

## How it works

**Assembly is agentic; reasoning is one-shot.**

1. Your agent follows a skill to build the prompt: parsing documents, condensing each slot to its token budget, laying the blocks out in the prescribed order. This session gets messy, with searches and dead ends and tool output everywhere. That's fine. It's the workshop.
2. The finished prompt is saved to a file (`out/<skill>.prompt.md`): each slot under its heading, the Ask at the end, per-slot token counts reported against budget.
3. The file runs one-shot in a fresh window:

   ```bash
   claude -p < out/marketing-insight.prompt.md
   ```

   The reasoning model never sees the workshop. Every token in its window was chosen on purpose.

## The 50% rule

Models reason best when the context window is about half full; past that, quality degrades before the window runs out. Skills therefore define budgets as shares of a fill target of roughly 50% of the model's window, and scale with it:

- a 1M-token window gets a ~500K-token prompt, where slots become serious blocks (a 150-200K product summary, a 150K market-research digest)
- a 200K-token window gets a ~100K-token prompt with the same shares

Treat 50% as a default, not dogma. Tune it per model, and when in doubt leave headroom. Most of the expertise is restraint about what to leave out.

## Anatomy of a context skill

Every skill in this repo has the same fixed skeleton, plus free-form notes:

| Section | What it answers |
|---|---|
| **Slots** | What belongs in the window, as named slots with fill shares. A filled slot is a block, anywhere from a few hundred tokens to 200K depending on the window |
| **Sources** | Where each slot's content comes from (your documents, the web, your `PERSONAL.md`) |
| **Assembly** | The order blocks are laid out in, and why that order matters |
| **Ask** | The final question template. Decision-sized, not essay-sized |
| **Expertise Notes** | The free-form part: why this structure, the mistakes amateurs make |

The fixed skeleton makes skills reviewable and machine-checkable. The notes carry the judgment.

## Skills

| Skill | Use it for |
|---|---|
| [`skills/marketing-insight`](skills/marketing-insight/SKILL.md) | Marketing strategy for a specific company, grounded in its actual situation |
| [`skills/recruiting-screen`](skills/recruiting-screen/SKILL.md) | Writing a JD or screening candidates against what the team actually needs |
| [`skills/sales-outbound`](skills/sales-outbound/SKILL.md) | Account research and outbound that reads like you did the homework |

Want a domain that isn't here? Write it with [`meta/writing-context-skills`](meta/writing-context-skills/SKILL.md) and open a PR.

## Worked example

[`examples/posthog`](examples/posthog/) runs `marketing-insight` end to end on PostHog, using public sources only: the assembled slot files, the final prompt, a naive same-material baseline, and both one-shot outputs. The two runs converge on similar insights; the difference is the shape. The skilled ask forces three prioritized moves, each with a cited slot, an impact pathway to a real number, and a two-week falsification test. The naive ask produces a good essay.

## PERSONAL.md

Skills refer to a `PERSONAL.md`, a plain markdown file of facts about you and your company that no search engine has: your positioning, your constraints, what you've already tried. It stays local. Skills read it; nothing uploads it. Start from [`PERSONAL.md.example`](PERSONAL.md.example).

This is what makes the output yours. Domain expertise decides the structure of the prompt, and `PERSONAL.md` supplies the facts that generic advice never has.

## Quickstart

1. Copy a skill folder into wherever your agent reads skills (`.claude/skills/`, or just paste the file into context).
2. Fill in `PERSONAL.md` from the example.
3. Tell your agent the task and target window size. It assembles `out/<skill>.prompt.md` per the skill and reports token counts.
4. Run the reasoning one-shot: `claude -p < out/<skill>.prompt.md` (or any model's headless/API equivalent).

Works with any agent that can read a markdown file and follow instructions. That's the point.

## Why one-shot?

Because the prompt file is the product. When someone who knows the domain picks the right half-window of tokens, a single well-built prompt beats an agentic pipeline retrieving fragments by similarity. And unlike an agent run, a prompt file is an artifact: you can review it before spending the tokens, rerun it on a better model next month, and A/B two assemblies of the same task. The reasoning window stays clean because the assembly debris stayed in the assembly session. When a corpus genuinely exceeds the window, a context skill still tells your agentic search what to go get.

## Contributing

Read [`meta/writing-context-skills`](meta/writing-context-skills/SKILL.md). The bar: a stranger's agent can assemble the prompt from your skill without asking a single question.

## License

MIT
