You are doing a comprehensive **funnel teardown** on a competitor for marketing intelligence.

## Target

**Brand**: {{BRAND_NAME}}
**Primary domain**: {{PRIMARY_DOMAIN}}
**Niche**: {{NICHE}}
**Why we care**: {{WHY_INTERESTED}}

## URLs to investigate (start here, discover more as you go)

{{URL_LIST}}

Plus any URLs you discover during the investigation (review aggregators, alt funnel domains, founder profiles, etc.).

## What I need extracted (be exhaustive)

### 1. Funnel architecture (the most important part)
- For each landing page: what's on the page (sketch the hero / VSL / quiz / form / sections / CTA)
- What's the funnel step sequence? Cold ad → which LP → what comes next (quiz? VSL? webinar? booking?) → opt-in → checkout or call → upsell?
- Is there a VSL? If yes — estimated length, structure (hook → story → mechanism → offer → close)
- Quiz/intake: what does the user have to answer? How many steps? What does it gate?
- Webinar funnel: live vs evergreen? What's pitched at the end?
- Application form fields — what does the brand ask before pricing? Income, revenue, role, capital, weight goal, etc?
- Calendar booking step? Sales call structure (qualification vs offer)?
- Checkout flow — direct payment, payment plan, subscription?

### 2. Offer architecture (the full ladder)
- What's the LITERAL offer at each tier? Free trial, $X starter, $Y main, $Z premium?
- Deliverables at each tier (sessions, content, software access, coaching, refund terms)
- Guarantees offered? Money-back terms? Effort-conditional refunds?
- Subscription mechanics if recurring
- Upsells / one-time offers after checkout

### 3. Positioning & messaging
- Hero headline + subheadline (verbatim where possible)
- Big promise (the outcome they sell)
- Who they say they help (ICP positioning copy)
- Anti-positioning (who they say they DON'T help — many brands skip this; flag if present)
- Authority / proof stack (logos, case studies, testimonials, named numbers, "as seen in")
- Featured case studies — how many, what stats, do they recycle the same names everywhere?
- Founder-led vs brand-led messaging

### 4. Tech stack (best inference)
- LP builder (ClickFunnels? Kajabi? Webflow? Custom Next.js? GoHighLevel? Leadpages?)
- Booking tool (Calendly? Acuity? GHL? Cal.com?)
- Pixel / analytics (Meta Pixel, GA4, TikTok pixel, Pinterest tag?)
- Email capture / nurture (Klaviyo? ConvertKit? ActiveCampaign? HubSpot? GHL?)
- Webinar platform (EverWebinar? WebinarJam? Demio? Zoom Webinars?)
- Checkout (Stripe? PayPal? ClickFunnels checkout? Native Shopify?)
- CRM (Salesforce? HubSpot? GHL? Proprietary?)

Tags work: "use Wappalyzer signatures + JS payloads + URL patterns to infer." If you can fetch the LP, look for fingerprint markers.

### 5. Sales mechanics (from public review sites)
Use Trustpilot, BBB, Reddit, Ippei, Marks Insights, Better Business Bureau, Business Money, Course review aggregators. Capture:
- How aggressive is the sales call? Phone scripts described in reviews?
- Common objections and how reps handle them
- Refund disputes, BBB filings, common complaint themes
- Student/customer outcomes reported (positive + skeptical)
- Cancellation friction

### 6. Founder & brand positioning
- Founder name, origin story they tell
- Co-founders / executive team (verify with LinkedIn)
- Personal brand vs institutional brand split — which is featured in ads/content?
- Credibility stack (which media mentions, podcasts, case studies they use repeatedly)
- Where the founder lives, lifestyle imagery used in ads
- Any controversies, FTC actions, BBB complaints worth knowing

### 7. What to MODEL / DIFFERENTIATE / AVOID
For each finding tag whether it's:
- **MODEL** (works at scale, worth copying or testing)
- **DIFFERENTIATE** (the brand does this loudly; position opposite)
- **AVOID** (gray-area, FTC risk, or brand-damaging)

Be opinionated. The reader is a marketer who wants tactical takeaways.

## Output format

A single comprehensive markdown report. Use clear hierarchical sections (## headers per major section, ### for sub-sections). Quote ad copy + LP copy verbatim where useful. Include all URLs you fetched.

Tag each major claim with a confidence level: **high** (directly observed), **medium** (inferred from reviews/multiple sources), **low** (single source or speculation).

Target length: 1500-3500 words. Don't pad — every paragraph should contain a fact, a quote, or an action item.

## Constraints
- WebFetch may hit login walls or anti-bot. If a URL fails, fall back to review sites + search engines to reconstruct what's on the page.
- Do NOT submit any forms or enter the sales pipeline. Public observation only.
- Use review aggregators heavily — they describe internal mechanics outsiders can't see.

Save your final report content as your response. The skill caller will write it to disk.
