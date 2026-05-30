---
name: funnel-spy
description: Deconstruct a competitor's full marketing funnel from ad to checkout. Use when the user says "/funnel-spy", "analyze the funnel for X", "spy on X's funnel", "teardown X's funnel", "how does X sell", "what's X's funnel architecture", or after `/competitor-discovery` returns a target worth deep-diving. Takes a brand name or URL and produces a comprehensive teardown covering: funnel architecture (ad → LP → opt-in → call/checkout → upsell), offer ladder, pricing, positioning, tech stack, sales mechanics, founder/brand, and MODEL/DIFFERENTIATE/AVOID action items.
---

# Funnel Spy

Produces a comprehensive funnel teardown for any competitor — what they sell, how they sell it, and the tactics behind the scenes.

## How it works

This skill is LLM-driven (WebFetch + WebSearch + Claude synthesis). It does NOT run scrapers or page-direct scrapes - it relies on what's accessible via the public web + review aggregators + founder profiles. For ad data, use `/competitor-discovery` first.

The skill is a directed research workflow:
1. Identify the target (brand name, primary URL, founder, ICP context)
2. Spawn a research agent with the comprehensive teardown prompt
3. Agent does WebFetch on key URLs + review-site mining + founder lookup
4. Agent synthesizes a structured report
5. Save to `~/competitor-research/<brand-slug>/<YYYY-MM-DD>/funnel-teardown-<brand>.md`
6. Summarize the top findings to the user

## Step-by-step workflow

### Step 1 - Identify the target

Required inputs:
- Brand name OR primary URL (one is enough; if you have both, even better)
- Niche/category (e.g. "weight loss telehealth", "AI cohort program", "ecom dropshipping coach") — helps the agent contextualize

Optional but useful:
- Page IDs from `/competitor-discovery` output
- Known LP URLs (cold ad LP, application/quiz page, pricing page)
- Founder name
- Why the user is interested (helps the agent frame MODEL/DIFFERENTIATE/AVOID)

If the user provides only a brand name, do a quick search to find their primary domain + 2-3 LP URLs before spawning the agent. Otherwise the agent burns time on discovery.

### Step 2 - Spawn the teardown agent

Use the prompt template at `~/.claude/skills/funnel-spy/templates/teardown-prompt.md`. Substitute the target details into the placeholders.

Pass the prompt to a `general-purpose` agent (or `Explore` if read-only). Spawn it via the Agent tool. Time budget: 5-15 min depending on complexity.

### Step 3 - Save the output

When the agent returns, write the result to:
```
~/competitor-research/<brand-slug>/<YYYY-MM-DD>/funnel-teardown.md
```

Where `<brand-slug>` is kebab-case version of the brand name (e.g. "hers", "noom", "v-shred").

If `/competitor-discovery` already created a folder for this niche, reuse the same folder structure. Otherwise create fresh under `~/competitor-research/`.

### Step 4 - Summarize for the user

Show the user:
1. **One-line summary**: who this competitor is and what they sell
2. **Their funnel architecture in 5-7 steps** (cold ad → ... → ... → checkout)
3. **Top 3 things to MODEL** (proven tactics worth copying)
4. **Top 2 things to DIFFERENTIATE** (where to position the opposite)
5. **Any AVOID items** (gray-area or brand-damaging tactics)
6. The output file path

Keep the chat summary tight — under 400 words. The full report is in the file for the user to read.

## When to use vs not use this skill

**Use it for:**
- A specific competitor the user already cares about
- After `/competitor-discovery` identifies a scaled winner (long-runner with high ad count)
- When the user asks "how does X actually sell" or "what's their offer stack"
- Modeling a competitor's mechanic before launching your own

**Don't use it for:**
- Finding NEW competitors (use `/competitor-discovery`)
- Pulling competitor ad creatives (use `/competitor-discovery --pages PID`)
- Replicating their site (use `/create-websites` with their LP as reference)
- Live VSL/webinar recording (this skill is WebFetch-only — no Playwright recording yet)

## Output format

The teardown report has 7 sections:

1. **Funnel architecture** — cold ad → LP → opt-in/quiz → call/checkout → upsell. Sketch every step.
2. **Offer architecture** — full ladder with prices, deliverables, guarantees, refund terms.
3. **Positioning & messaging** — hero headline, big promise, ICP framing, proof stack, case studies.
4. **Tech stack** — LP builder, booking, webinar, email, payments, pixel, CRM.
5. **Sales mechanics** — call structure, objection handling, refund disputes (from reviews).
6. **Founder & brand** — origin story, partnership structure, personal vs institutional brand split.
7. **Action items** — MODEL (worth copying) / DIFFERENTIATE (position opposite) / AVOID (gray-area).

Each finding includes a confidence tag (high / medium / low) so the reader knows what's directly observed vs inferred.

## Limitations

- **Anti-bot walls**: many high-spend funnels block scrapers. Reports work from review aggregators (Ippei, Marks Insights, BBB, Trustpilot, Reddit) when direct LP scrape fails.
- **No live VSL transcription**: WebFetch can't watch a 30-min VSL. The agent infers VSL structure from review descriptions.
- **No checkout walk-through**: the skill doesn't enter purchase pipelines. Pricing is inferred from public sources.
- **Email sequences not captured**: would require throwaway-email signup over time. Not in MVP scope.

If the user needs any of those, escalate: "we can extend with Playwright + Whisper + IMAP polling — about a day of work." Don't pretend the skill can do it.

## Quick reference

| User intent | What to do |
|---|---|
| "Funnel-spy Hers" | Spawn agent for `hers.com / forhers.com` weight loss funnel |
| "Analyze Noom's funnel" | Spawn agent for `noom.com` |
| "Teardown the top competitor from yesterday's scan" | Read `~/competitor-research/<niche>/<date>/top-10-handoff.json`, pick top entry, spawn agent for that brand |
| "What does X sell?" | Spawn agent with X's brand + domain |
