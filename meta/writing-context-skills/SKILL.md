---
name: writing-context-skills
description: Write a new context skill for your own domain — the meta-skill behind this repo. Use when creating or reviewing a context skill, or when a domain you need is missing from the skills directory.
---

# Writing Context Skills

A context skill encodes how an expert fills a context window for one recurring task. You are not writing tips — you are writing an **assembly procedure** precise enough that a stranger's agent can follow it without asking a question. That is the acceptance bar.

## Process

### 1. Pick a task, not a domain

"Marketing" is a domain; "extract this quarter's marketing moves for a specific company" is a task. A skill covers ONE recurring task with a decision-sized output. If the output is an essay, narrow the task.

### 2. Interview the expert (or yourself)

The expertise you're bottling is mostly *selection* and *ordering*. Ask:

- When you do this well, what do you look at **first**? What do you deliberately **ignore**?
- What does the amateur version get wrong?
- What piece of information, when missing, makes you refuse to answer?
- What order do you want the material in front of you?

The answers to "what do you ignore" and "what makes you refuse" become Expertise Notes and empty-slot rules — they carry more value than the happy path.

### 3. Define Slots (5–7)

Each slot answers a question the final Ask depends on. For each: a name, what it contains, and a **fill share** — its proportion of the assembled prompt. Shares scale with the window: the ceiling is the **fill target, ≈50% of the reasoning model's window** (the repo's operating heuristic — past half full, quality degrades before the window runs out). At 1M that means slots become 100K+ blocks; a thin corpus doesn't need to reach the target.

Three rules:

- If two slots are always filled from the same source with the same content, merge them.
- If a slot's content wouldn't change the answer, it isn't a slot — cut it.
- State the **cut priority**: which slots shrink first when over target, and which are untouchable.

Mark what must stay **verbatim** (wording-as-evidence) versus what should be condensed (numbers into tables).

### 4. Name Sources per slot

Where does the content come from — the user's documents, specific public pages, `PERSONAL.md` sections? Name real places, not "research the company". Say what to do when a source is empty: substitute, ask the user, or refuse.

### 5. Fix Assembly with reasons

Order is a claim about how the model should read: stable facts before volatile ones, contrasting material adjacent, constraints last (nearest context binds hardest). Write the *why* for your order — an order without reasons gets shuffled by the next contributor.

### 6. Write the Ask

Decision-sized: bounded count, time horizon, falsifiability, and an explicit instruction to respect the constraint slot. If the expert would sometimes refuse to answer ("not enough signal"), give the Ask a refusal path — see `sales-outbound`'s NO SEND.

### 7. Specify Assemble & Run

Every skill ends by materializing the prompt as a file and running it one-shot: write to `out/<skill>.prompt.md` (slots under numbered headings, Ask last), report per-slot token counts against shares, then `claude -p < out/<skill>.prompt.md` (or any headless equivalent) in a clean window. The principle to preserve: **assembly is agentic; reasoning is one-shot** — the reasoning window never contains the search-and-summarize debris that produced it.

### 8. Distill Expertise Notes

4–6 bullets of negative space: the mistakes, the counter-intuitive rules, the "this slot is the whole game" emphasis. If a note doesn't change what someone assembles, cut it.

## Review checklist

- [ ] Frontmatter `description` states the trigger ("Use when…") concretely
- [ ] Every slot traces to the Ask; every Source names a real place
- [ ] Fill shares sum to ~100% with a stated cut priority; the 50% fill target is named as the ceiling
- [ ] Assembly order has stated reasons; the prompt is written to a file and run one-shot
- [ ] Ask is decision-sized and constraint-bound; refusal path exists if the expert would refuse
- [ ] A stranger's agent could assemble the prompt **without asking a single question**
- [ ] Nothing in the skill requires this repo's runtime — because there isn't one
