# Part 1: What You're Getting

A Claude Code skill that deconstructs any competitor's entire marketing funnel from the outside. You give it a brand or URL, and it spawns a research agent that pulls everything from the public web - landing pages, review sites, founder profiles, Trustpilot, Reddit, BBB - and returns a structured 7-section teardown.

I walk through this skill in the Meta Ads + Claude Code video here: https://youtu.be/_TODO_VIDEO_URL_

This is the workflow that lets you reverse-engineer a competitor's funnel in 5-15 minutes without ever visiting their checkout. Use the output to model what works, position against what doesn't, and avoid what's brand-damaging - all before you spend a dollar on ads.

## What It Does

You give it a brand name or URL. It returns:

1. **Funnel architecture** - the full path: cold ad → landing page → opt-in/quiz → call/checkout → upsell. Sketched step by step.
2. **Offer architecture** - every product, every price, every guarantee, every refund term. The complete offer ladder.
3. **Positioning & messaging** - hero headline, big promise, ICP framing, proof stack, case studies.
4. **Tech stack** - LP builder, booking tool, email platform, webinar software, checkout, CRM, pixels.
5. **Sales mechanics** - call structure, objection patterns, refund disputes, cancellation friction (mined from review aggregators).
6. **Founder & brand** - origin story, co-founders, personal vs institutional brand split, lifestyle imagery.
7. **Action items** - tagged MODEL (worth copying), DIFFERENTIATE (position opposite), AVOID (gray-area or brand-damaging).

Every claim has a confidence tag (high / medium / low) so you know what's directly observed vs inferred.

## How It Works

This is LLM-driven, NOT a scraper. It uses Claude's WebFetch and WebSearch tools to gather public web data, then synthesizes a structured report. No paid scraping infra. No anti-bot fights.

The skill runs in 5-15 minutes depending on competitor complexity. Output saves to `~/competitor-research/<brand-slug>/<YYYY-MM-DD>/funnel-teardown.md`.

## What You Need

- **Claude Code** - https://claude.ai/code
- That's it. No API keys, no paid tools, no setup beyond cloning the skill.

## Heads Up

- **No live VSL transcription** - WebFetch can't watch a 30-minute video. The agent infers VSL structure from review descriptions.
- **No checkout walk-through** - skill doesn't enter purchase pipelines. Pricing is inferred from public sources.
- **No email sequence capture** - would require throwaway signup over time. Not in scope.
- **Anti-bot walls** sometimes block direct landing-page fetches. The skill falls back to review aggregators (Ippei, Trustpilot, BBB, Reddit, Marks Insights) automatically.

## Pairs Well With

- `/competitor-discovery` - finds WHO to spy on, then this skill goes deep on the top targets.
- `/ad-strategy` - feeds the teardown into your strategy as MODEL/DIFFERENTIATE/AVOID inputs.

---

# Part 2: Copy-Paste This Into Claude Code

```
I want you to install the funnel-spy Claude Code skill from https://github.com/bosar-academy/cc-funnel-spy and walk me through setup.

Step 1 - Install the skill:

Run:
  git clone https://github.com/bosar-academy/cc-funnel-spy ~/.claude/skills/funnel-spy

Confirm the folder exists at ~/.claude/skills/funnel-spy/ with SKILL.md inside.

Step 2 - Smoke test:

Run a test teardown on a public brand to confirm the skill activates correctly. Pick Noom (noom.com) - it's a public weight-loss app with a rich funnel, perfect for testing.

Trigger the skill by asking me to run:
  /funnel-spy noom.com

The skill should:
- Spawn a research agent
- Take 5-15 minutes pulling from Noom's site, Trustpilot, Reddit, etc.
- Write a structured 7-section report to ~/competitor-research/noom/<today>/funnel-teardown.md
- Summarize the top findings (funnel architecture, top 3 MODEL items, top 2 DIFFERENTIATE items) in chat

Open the file and confirm it has all 7 sections filled in.

Step 3 - Confirm I'm ready:

Tell me the skill is installed and remind me of the trigger phrases:
- "/funnel-spy <brand>"
- "analyze X's funnel"
- "teardown X"
- "what's X's funnel architecture"
- "how does X actually sell"

Also tell me it pairs well with:
- /competitor-discovery (finds WHO to spy on)
- /ad-strategy (consumes the teardown as input for MODEL/DIFFERENTIATE/AVOID action items)

That's it - the skill is ready.
```
