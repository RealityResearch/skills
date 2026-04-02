---
name: content-engine
description: "Generate social content from your actual work. Use when user says 'write tweets', 'draft content', 'build in public', 'content from work', 'what did we build', 'social media posts', 'newsletter draft', or wants to turn recent project activity into posts."
---

# /content-engine

Scan your recent work and generate social content that shows what you built. Tweets, threads, LinkedIn posts, newsletters, TikTok scripts, captions. All derived from real work, not made up.

## Input

Optional arguments:
- `days:N` -- how many days back to scan (default varies by format)
- `format:tweet|thread|article|newsletter|linkedin|tiktok|caption` -- output format (default: tweet)

If no arguments, defaults to scanning the last 3 days and producing tweets.

## Process

### Step 1: Scan Recent Work

Look for evidence of recent work in the current project directory. Scan:
- Git log (commits, branches, PRs)
- Recently modified files
- README changes, new features, bug fixes
- Any build logs, test results, or deployment records

Default scan window varies by format:
- `tweet`, `thread`, `caption`: 3 days
- `article`, `linkedin`, `tiktok`: 5 days
- `newsletter`: 7 days

Extract:
- **What was built**: new features, tools, integrations, scripts
- **What was fixed**: bugs, improvements, performance gains
- **What was shipped**: deployments, releases, launches
- **Metrics**: lines of code, files changed, tests passing, performance numbers

Ignore: routine maintenance, config changes, dependency bumps -- anything not interesting to an outside audience.

### Step 2: Identify Highlights

Pick the 3-5 most interesting things from the scan. Prioritize:
1. Things that sound impressive to other builders
2. Concrete outcomes with numbers ("cut build time from 4 min to 30 sec", "handles 10K requests/sec")
3. Patterns and insights, not just features
4. Things that show how you work (process, decisions, trade-offs)

### Step 3: Draft Content

---

**Format: tweet** (default)
- 1-3 standalone tweets, each under 280 chars
- Each tweet should work independently
- Lead with the most concrete, specific detail
- No hashtags unless they're organic

---

**Format: thread**
- 3-5 tweets connected by narrative
- Hook tweet first (the most surprising or impressive fact)
- Build from specific to insight
- End with a takeaway or "more soon"

---

**Format: article**
- 800-1500 words
- Written for X/Twitter long-form posts
- Cold open with a specific build detail or outcome
- Structured around one theme or insight
- Show the system: what it does, how it works, what surprised you
- Ends with implication or what's next
- No headers or formatting (X long-form is plain text)

---

**Format: newsletter**
- 1000-2000 words, markdown formatted
- Scans more days (default 7) to accumulate enough material
- Structure:

```
## Subject line (specific, not clever)

[Personal opener -- 2-3 sentences. What happened this week, what you were
thinking about, what surprised you.]

### [Theme 1: The biggest build]
[What you built, how it works, why it matters. Include the stack, the
numbers, the "aha" moment. 2-3 paragraphs.]

### [Theme 2: A pattern or insight]
[Something you noticed across the work. A principle, a friction pattern,
a tool discovery. 1-2 paragraphs.]

### Quick hits
- [2-4 bullet points of smaller things worth mentioning]

### What's next
[1 paragraph on what you're building next.]
```

---

**Format: linkedin**
- 150-300 words
- Proper capitalization throughout
- Structure:

```
[Hook line -- the most impressive outcome, stated clean]

[2-3 short paragraphs explaining what was built and why it matters]

[The leverage insight -- one sentence that reframes what this means
for solo operators / small teams / the industry]

[Soft CTA -- a question, not a "follow me"]
```

- No hashtags. No emoji spam. Maybe one emoji if it's organic.
- Show expertise through specifics, not credentials.

---

**Format: tiktok**
- NOT a word-for-word script. Talking points for recording.
- Structure:

```
## Hook (first 3 seconds)
[One sentence that stops the scroll]

## Setup (10-15 seconds)
[What you're showing and why it's interesting. 2-3 talking points.]

## Demo/Proof (15-30 seconds)
[What to show on screen. Specific visual direction.]

## Payoff (5-10 seconds)
[The "so what" -- one sentence]

## Suggested visuals
[Screen recording of X, terminal showing Y, side-by-side of Z]

## Estimated length: [30s | 60s | 90s]
```

---

**Format: caption**
- 2-4 lines max
- Pairs with a screenshot, screen recording, or demo video
- Structure:

```
[what the visual shows -- one line]
[the insight or implication -- one line]
[optional: tool stack or "more soon"]
```

---

### Step 4: Output

Present all drafts inline for review.

If the user wants them saved, write to a file named: `content-[format]-[YYYY-MM-DD].md`

## Cross-Posting Guide

The same work can produce content across all platforms:

1. `format:tweet` -- daily or every 2-3 days. Quick hits.
2. `format:tiktok` -- when a build has a visual demo.
3. `format:caption` -- pairs with the screen recording or screenshot.
4. `format:linkedin` -- weekly. Broader audience framing.
5. `format:newsletter` -- weekly or biweekly. The full digest.
6. `format:article` -- monthly or for milestones. Deep dive.

Each format reshapes the SAME highlights for different audiences and attention spans. Never create content from scratch for each platform; always derive from the actual work.

## Behavior Rules

1. **Specific beats vague.** "Built a clip extraction tool that processes 1hr of video in 4 minutes" not "made some cool AI stuff."
2. **Show the work, not the hype.** What it does, how it works, what surprised you.
3. **Numbers beat adjectives.** Always.
4. **No fabrication.** Only reference work that actually shows up in the scan. If the scan is thin, say so and ask if the user wants to provide context manually.
5. **Draft only.** Never post anything automatically. Always present for review first.
6. **Platform-native.** Each format should feel native to its platform, not like the same text copy-pasted everywhere.
