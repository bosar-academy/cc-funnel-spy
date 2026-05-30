# funnel-spy

LLM-driven competitor funnel teardown. Takes a brand or URL, returns a structured report on funnel architecture, offer ladder, positioning, tech stack, sales mechanics, founder, and tactical action items.

## How it works

1. Claude reads `SKILL.md` for instructions
2. Spawns a research agent with the prompt at `templates/teardown-prompt.md`
3. Agent does WebFetch + review-site mining + founder lookup
4. Synthesizes a structured markdown report
5. Saves to `~/competitor-research/<brand-slug>/<YYYY-MM-DD>/funnel-teardown.md`

## Invocation

Via Claude Code:
- "/funnel-spy hers"
- "analyze Noom's funnel"
- "teardown Power Plate Beauty & Wellness"
- "what's V Shred's funnel architecture"

Or right after `/competitor-discovery`:
- "Run /funnel-spy on the top entry from yesterday's scan"

## Output

7-section report:
1. Funnel architecture (cold ad → LP → opt-in → checkout/call → upsell)
2. Offer architecture (full ladder, prices, guarantees)
3. Positioning & messaging (hero, ICP, proof stack)
4. Tech stack (LP builder, booking, webinar, checkout)
5. Sales mechanics (call structure, objections, refund disputes)
6. Founder & brand (origin, co-founders, lifestyle)
7. Action items (MODEL / DIFFERENTIATE / AVOID)

Each claim has a confidence tag (high / medium / low).

## Limitations

- WebFetch only - no live VSL transcription, no email-sequence capture, no Playwright crawling
- Anti-bot walls may block direct LP scraping; falls back to review aggregators (Ippei, BBB, Trustpilot, Reddit)
- Does NOT enter sales pipelines (no form submission)
- Pricing inferred from public sources; deep checkout/upsell flow requires manual purchase

If you need any of those, extend with Playwright + Whisper + IMAP - separate effort.

## Pairs well with

- `/competitor-discovery` - identifies WHO to spy on
- `/create-websites` - takes the funnel teardown and lets you rebuild a competing LP
