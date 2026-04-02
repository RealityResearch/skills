---
name: audience-finder
description: "Research ideal customer profile and develop advertising strategy from a project brief. Use when user says 'find my audience', 'who should I target', 'ICP analysis', 'ad strategy', 'audience research', 'customer profile', or describes a product/service they want to market."
---

# /audience-finder

Analyze a project brief to identify the ideal customer profile and develop an advertising strategy. One brief in, full targeting plan out.

## Input

Provide a project brief. This can be:
- A one-line description ("I sell AI automation consulting to agencies")
- A paragraph describing the product, market, and goals
- A URL to a landing page or product page (Claude will read it)
- A document or file path to an existing brief

If no brief is provided, ask: "What are you selling, and to whom? Give me a one-liner and I'll take it from there."

## Process

### Step 1: Extract Project Context

From the brief, identify:
- What is being sold or promoted
- What industry or vertical
- What stage (pre-launch, growing, mature)
- Price point if mentioned
- Any existing audience data

### Step 2: ICP Development

Build the ideal customer profile across three dimensions:

**Demographics:**
- Age range
- Income bracket
- Location (geo, urban/suburban/rural)
- Job title / role
- Company size (if B2B)

**Psychographics:**
- Top 3 pain points (specific, not generic)
- Aspirations (what does "winning" look like for them?)
- Media consumption (where do they spend attention?)
- Values and identity signals
- Communities they belong to

**Behavioral:**
- Buying triggers (what event makes them search for this?)
- Objection patterns (top 3 reasons they say no)
- Decision timeline (impulse, days, weeks, months?)
- Research behavior (do they compare, ask peers, read reviews?)
- Current alternatives (what are they using instead of you?)

### Step 3: Audience Segmentation

Identify 3-5 distinct audience segments. For each:
- Segment name (memorable, specific)
- Size estimate (relative: largest, medium, niche)
- Priority ranking (1 = highest conversion potential)
- One-sentence description
- Why they buy (the specific trigger)
- Why they don't buy (the specific objection)

### Step 4: Messaging Angles

For each segment, develop 3 hook angles:
- **Pain hook:** leads with the problem they feel right now
- **Outcome hook:** leads with the result they want
- **Proof hook:** leads with evidence (number, case study, comparison)

Each hook should be a single sentence that could open an ad or landing page.

### Step 5: Ad Strategy

**Platform recommendations:**
- Which platforms for which segments (Meta, YouTube, TikTok, X, LinkedIn, Reddit, Google)
- Why each platform fits (audience overlap, content format, intent type)

**Content format per platform:**
- Short-form video (TikTok, Reels, Shorts)
- Long-form video (YouTube)
- Static image + copy (Meta, LinkedIn)
- Carousel (LinkedIn, Instagram)
- Text-first (X, Reddit)

**Budget allocation guidance:**
- Split by platform (percentages)
- Split by funnel stage (awareness, consideration, conversion)
- Minimum viable test budget
- Scaling signals (when to increase spend)

**KPI targets by funnel stage:**
- Top of funnel: CPM, reach, video view rate
- Middle of funnel: CTR, CPC, engagement rate
- Bottom of funnel: CPA, ROAS, conversion rate
- Benchmarks for the specific industry if known

## Output Format

Write a structured markdown document with clear sections for each component above. Be specific with numbers, platforms, and tactical recommendations. Avoid vague generalities.

Present the full analysis inline, then ask if the user wants it saved to a file.

## Behavior Rules

1. **Specific over generic.** "CFOs at mid-market SaaS companies ($10-50M ARR)" not "business decision makers."
2. **Actionable recommendations.** Every section should end with something the user can do this week.
3. **Honest about unknowns.** If the brief is thin, say what you're assuming and flag where more data would sharpen the analysis.
4. **No fluff.** Skip the "in today's competitive landscape" throat-clearing. Start with the answer.
5. **Numbers when possible.** Estimated CPMs, conversion rates, budget minimums. Ranges are fine. Vague is not.
