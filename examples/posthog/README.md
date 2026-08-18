# Worked example: marketing-insight on PostHog

One full run of the [`marketing-insight`](../../skills/marketing-insight/SKILL.md) skill against a real company, using public sources only, with a same-material baseline for comparison.

PostHog was chosen because its public handbook documents positioning, ICP, and brand constraints in the company's own words, so public pages can stand in for the `PERSONAL.md` internal facts the skill normally expects. This is an outside-in exercise by people unaffiliated with PostHog; treat the outputs as a demo of prompt structure, not as advice to PostHog.

## Files

| File | What it is |
|---|---|
| [`slots/`](slots/) | The six slot files, assembled per the skill's Sources rules. Verbatim quotes carry source URLs; collected 2026-08-17 |
| [`marketing-insight.prompt.md`](marketing-insight.prompt.md) | The assembled prompt: slots in the skill's prescribed order, the skill's Ask at the end (~3.7K tokens) |
| [`naive.prompt.md`](naive.prompt.md) | The baseline: the same six files, shuffled, no slot framing, generic ask ("What marketing moves should PostHog make?") |
| [`marketing-insight.output.md`](marketing-insight.output.md) | One-shot output of the skilled prompt via `claude -p` |
| [`naive.output.md`](naive.output.md) | One-shot output of the naive prompt via `claude -p` |

## What the comparison shows

Both prompts contain the same facts, so both outputs land on similar core insights (the coding-agent install channel, the competitor pricing-cliff cohort). The difference is the shape of the result:

- The skilled output obeys the Ask: exactly three moves, each citing the slot its insight came from, each with an impact pathway to a specific slot-4 number and a two-week falsification test, plus a constraint check and a note on what was cut and why.
- The naive output is a good essay: six reasonable recommendations, unbounded, without kill criteria or explicit constraint binding.

Structure is what buys decision-readiness. The material was identical.

## Honest caveats

- This corpus is thin (~3.7K tokens), far below the 50% fill target. Public sources ran out before the budget did, and the skill says not to pad. A run on real internal documents is where the fill shares start doing serious work.
- Slot 4 (channel and funnel performance) is a public proxy built from published ARR figures and pricing-page claims. The file says so at the top.
- Review-site quotes that sit behind logins were replaced with aggregate phrasings and marked as such.

## Reproduce

```bash
claude -p < marketing-insight.prompt.md
claude -p < naive.prompt.md
```

Outputs vary run to run. The structural difference between the two does not.
