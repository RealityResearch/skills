---
name: competitive-radar
description: "One-shot competitive intelligence for any company or market. Use when user says 'research this company', 'competitive analysis', 'who are the competitors', 'analyze this market', 'company profile', or provides a company URL to investigate."
---

# /competitive-radar

Profile any company from its web presence. Map the site, scrape key pages, synthesize intelligence. One command, full picture.

## Input

Provide a company domain or name:
- `competitive-radar example.com`
- `competitive-radar "Acme Corp"`
- Or just describe the company and Claude will find it

Optional flags:
- `--topic pricing` -- focus the analysis on a specific area (pricing, team, products, investors, hiring)

If no input is provided, ask: "Which company do you want to profile? Give me a domain or company name."

## Process

### Step 1: Map the Site

Visit the target domain and build a map of all pages. This is cheap and fast -- it just collects URLs without reading them.

Use web fetch or crawl to collect the sitemap or link structure. Target up to 100 URLs.

### Step 2: Filter and Prioritize URLs

**High value (always include if present):**
- `/about`, `/about-us`, `/company`, `/team`, `/leadership`
- `/pricing`, `/plans`, `/pricing-calculator`
- `/products`, `/solutions`, `/platform`, `/features`
- `/investors`, `/press`, `/news`, `/blog` (recent posts only)
- `/careers`, `/jobs` (signals growth and priorities)
- `/case-studies`, `/customers`, `/clients`
- `/contact`, `/locations`

**Skip:**
- `/privacy`, `/terms`, `/legal`, `/sitemap`, `/robots`
- Paginated archives beyond page 2
- Author/tag archives

Select the top 15-20 most valuable pages.

### Step 3: Scrape Selected Pages

Read each selected page and extract the content. Focus on main content, skip navigation and footers.

### Step 4: Synthesize Profile

From everything collected, build a structured intelligence report:

```markdown
# Company Profile: [Company Name]

**URL:** [domain]
**Analyzed:** [date]
**Pages Reviewed:** [N]

## Company Overview
Who they are, what they do, when founded, where headquartered, company size.

## Products / Services
Key offerings with descriptions. Pricing tiers if available.
How they position each product. What problems they claim to solve.

## Target Market
Who they sell to. Industries, company sizes, personas mentioned.
Case studies or customer logos if present.

## Team & Leadership
Key people and their backgrounds if mentioned.
Board members, investors, advisors.

## Market Position
How they differentiate from competitors (their own words).
Competitors they mention or compare against.
Awards, press mentions, social proof.

## Business Signals
- Hiring patterns (what roles are open = where they're investing)
- Recent news or announcements
- Funding history if mentioned
- Expansion signals (new markets, new products, new offices)

## Pricing Intelligence
Pricing model (per seat, usage, flat, freemium).
Specific prices if published. Enterprise "contact us" signals.
Free tier or trial details.

## Strengths
What they do well based on evidence (not marketing claims).

## Weaknesses / Gaps
What's missing from their site. What they don't talk about.
Where their positioning is weak or generic.

## Intelligence Gaps
What the website doesn't reveal. Suggest follow-up research
(LinkedIn for team, Crunchbase for funding, G2/Capterra for reviews).

## Source URLs
[List of all pages reviewed]
```

### Step 5: Topic Deep-Dive (if --topic specified)

If the user specified a topic focus, add an extra section with deeper analysis on that area:

- `--topic pricing`: Detailed pricing comparison table, hidden costs, discount signals
- `--topic team`: Org chart reconstruction, key hire patterns, LinkedIn profile summaries
- `--topic products`: Feature matrix, product roadmap signals, integration ecosystem
- `--topic investors`: Funding rounds, investor profiles, valuation signals
- `--topic hiring`: Open roles categorized, growth trajectory, tech stack from job posts

## Output

Present the full profile inline. Then ask if the user wants it saved to a file.

If saved, use the naming convention: `[company-slug]-profile-[YYYY-MM-DD].md`

## Behavior Rules

1. **Evidence-based.** Every claim should trace back to a specific page or quote. Don't infer what isn't there.
2. **Honest about gaps.** If pricing isn't public, say so. If the team page is empty, say so. Never fabricate.
3. **Signal over noise.** A careers page with 50 engineering roles and 2 sales roles IS the insight. Surface patterns.
4. **No stale data.** Note when blog posts or news items are dated. Flag if the site looks unmaintained.
5. **Actionable intelligence.** End with "what this means for you" -- how to compete, sell to them, or learn from them.
6. **Respect robots.txt.** If a site blocks crawling, note it and work with what's publicly available.
