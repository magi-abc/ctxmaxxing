<!-- slot 3: Competitive set | ~1.3K tokens | all material from public sources, collected 2026-08-17 -->

# Slot 3 — Competitive Set

Competitors with *why we win / why we lose*, in buyers' words wherever available.

## Amplitude

Their claim (amplitude.com): "A new era for product teams" — "From analytics to feedback to code, Amplitude brings AI into every step of building self-improving products." · "the highest performing analytics agent on the market" · "2M events per month free" · MCP + Claude Code/Cursor integrations.

Their pricing (amplitude.com/pricing, verbatim):

| Plan | Price | Notable limits |
|---|---|---|
| Free | "Free" | "2M Events/month forever", "10K monthly session replays", "2000 AI feedback records", "Limited Experiments, Guides & Surveys" |
| Plus | "Starts at $0" | first 2M events free, then scales with usage |
| Growth / Enterprise | "Custom" — contact sales | gates "Advanced Behavioral Exploration", "Data Access Controls", "Advanced User Mgmt (incl RBAC)", "Unlimited Monitoring and Alerts" |

Pricing read: bigger free event count than PostHog (2M vs 1M events), but the analyst-grade capabilities and governance are all behind "contact sales" — the self-serve ceiling arrives fast.

**We win because** (buyer's words):

> "Amplitude was very clunky and it was missing data points." — Brandon Jakobson, CTO, Zealot (switched to PostHog)

Plus: direct access to PostHog engineers instead of support agents (Zealot case study). Session replay linked natively to analytics events — Amplitude doesn't offer this natively.

**We lose because**: enterprise teams with dedicated analyst orgs default to Amplitude; its AI-agent story ("resolves 76% of customer issues on average across 4,900+ customers") lands with buyers who want managed outcomes, not tools.

## Mixpanel

Their claim (mixpanel.com): "Build faster, with direction" — "Product intelligence for the AI era: ground every decision in customer truth, wherever you build" · "lightning-speed queries powered by our proprietary database Arb" · "29K customers worldwide, 354% ROI, 6 mos time to payback."

Their pricing (mixpanel.com/pricing, verbatim):

| Plan | Price | Notable limits |
|---|---|---|
| Free | "Free forever" | "Up to 1M events / month", "10K session replays / month", "Unlimited" seats, "5 per seat" saved reports |
| Growth | "Starts at $0" | "First 1M Free" events, then "Up to 20M"/month; replays "20K free / month. Customizable (up to 500k)"; "Volume discounts available" |
| Enterprise | "Let's chat" | "Up to 1T events / month", "Custom pricing & terms" |

Startup hook: "first year is free on the Startup Plan" for companies founded within 5 years with "up to $8M in total funding" — a direct play for the same early-stage entry point PostHog's strategy depends on.

**We win because** (buyer's words):

> "We started throttling events. … When Mixpanel's pricing ramped up we looked at other platforms … but PostHog, which can do both experiments and analytics in one, was clearly the winner." — Alberto Santos, AssemblyAI (Mixpanel throttling meant "they only had a rough idea of usage")

**We lose because** (review aggregates, G2/blog comparisons): "Mixpanel has nicer charts and easier to find metrics" — PM-led teams wanting low learning curves pick Mixpanel; PostHog's UI is "overwhelming at first."

## Lightweight self-host alternatives (Plausible, Umami, Rybbit)

**We lose because** (HN, verbatim):

> "Posthog is pretty good but very pushy towards using their SaaS (understandably). Self hosting is not really advertised on their main site…"
>
> "I tried to self host Posthog … Hetzner bare metal server with 64gb of ram … running all 16 cores at 100% and didn't end up working. Posthog's stack is just way too heavy to self host effectively, and it's just not in the same category as Plausible, Umami, or Rybbit." — HN commenter (Rybbit creator)

Sources: https://amplitude.com/ · https://mixpanel.com/ · https://posthog.com/customers/zealot · https://posthog.com/customers/assemblyai · https://news.ycombinator.com/item?id=43920444 · https://www.g2.com/products/posthog/reviews
