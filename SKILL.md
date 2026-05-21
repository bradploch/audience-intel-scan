---
name: audience-intel-scan
description: Weekly audience intelligence scan for a DTC brand — pulls Reddit, TikTok/Instagram, news, and competitor messaging on the brand's category-defining topic, then synthesizes a master strategy doc + supporting raw docs + a designed HTML report. Use when the user asks for an "audience intelligence scan", "VoC scan", "trend scan", "what people are saying about <topic>", or wants a weekly audience report for a brand.
---

# Audience Intelligence Scan

A repeatable workflow that scans the internet for what's happening in a brand's category — Reddit, TikTok, Instagram, news, competitor messaging — and synthesizes the raw signal into ad-ready insights.

Originally built for a plastic-free coffee brand to monitor microplastics / non-toxic-living conversations. The template generalizes to any DTC brand whose audience lives in identifiable subreddits and creator niches.

---

## Brand Context (fill in before first run)

Edit this block per-brand. Keep it under 10 lines.

- **Brand:** `<BRAND>`
- **Site:** `<URL>`
- **Product (one line):** `<what it is + the core differentiator>`
- **Core problem we solve:** `<the customer pain in their own words>`
- **Audience archetypes:** `<3-5 segment names — e.g. The Anxious Optimizer, The Burnt-Out Skeptic, The Protective Parent>`
- **Category keywords:** `<10-20 terms that define the conversation — used in every search query>`

---

## Tools Required

| Tool | Used for |
|---|---|
| `firecrawl_search` | Discovery — finding Reddit threads, TikTok/Instagram pages, news articles by query |
| `firecrawl_scrape` | Deep scrape — full thread content, article bodies, competitor pages |
| `WebSearch` | Backup/complement to Firecrawl, especially for news within last 7 days |
| `WebFetch` | Targeted article reads when URL is already known |
| `Bash` (curl) | Reddit JSON API (`https://reddit.com/<thread-path>.json`) — best for full comment trees |
| Parallel subagents | Spawn 6-10 background agents, one per thread/cluster, to analyze content without polluting main context |
| File writes | Output the 3 markdown docs + 1 HTML report |

If Firecrawl is not available, fall back to WebSearch + curl-against-reddit-JSON. Firecrawl materially improves TikTok/Instagram discovery.

---

## Inputs

Optional flags:
- `--since <date>` (default: 7 days ago)
- `--output-dir <path>` (default: `./audience-intel/<YYYY-MM-DD>/`)
- `--focus <topic>` (default: rotates weekly — see "Weekly Focus Rotation" below)

---

## Workflow

### Step 0 — Set up output folder

```
<output-dir>/
  master-synthesis.md         # The strategy doc — the deliverable
  reddit-deep-dive.md         # Raw thread data + per-thread analysis
  cross-platform-research.md  # TikTok/Instagram/news/competitor raw data
  audience-intel.html         # Designed HTML report (mirrors master-synthesis)
  /raw/                       # Optional: per-thread JSON dumps, scrape results
```

### Step 1 — Breaking news sweep (10 min)

Search for news / policy / studies in the **last 7 days** on the brand's category themes. Build queries from `Category keywords` × `news verbs` (study, research, FDA, EPA, regulation, viral, trending).

Use both `WebSearch` and `firecrawl_search` (different result sets). For any high-signal hit, scrape the full article.

**Output:** Top of `master-synthesis.md` — "Breaking News Hook" section. If there's a single dominant story, flag it as "biggest hook of the week" with suggested ad/content angles.

### Step 2 — Reddit deep dive (45-60 min)

Subreddits to monitor: see `references/sources.template.md`. Fill in for your brand before first run.

**For each subreddit:**
1. `firecrawl_search` with `site:reddit.com/r/<sub> (<category keyword 1> OR <category keyword 2> OR ...)` filtered to past week
2. For top 3-5 hits per sub, `firecrawl_scrape` OR curl `https://reddit.com/<thread-path>.json` for full comment tree (curl-JSON usually has more depth)
3. Specifically search for `"<brand name>"` mentions across all of Reddit — both praise and complaints. Capture every one.

**Parallelize:** Once threads are identified, spawn subagents (parallel, up to 8 at once) with one thread cluster each. Each subagent returns: top quotes (verbatim), emotional tone, objections raised, language patterns, competitor mentions, any brand mention.

**Output:** `reddit-deep-dive.md` — section per subreddit, full quotes with URLs, per-thread analysis. Target 2,000-3,500 lines if signal warrants it.

### Step 3 — TikTok / Instagram / news / competitor scan (30-45 min)

Run in parallel with Step 2.

- **TikTok:** discovery pages + hashtags per `sources.template.md`
- **Instagram:** same hashtags + rotating creator list
- **News:** category-specific outlet list
- **Competitors:** scrape homepage + recent blog/social for each — note any new claims, offers, or angles

**Output:** `cross-platform-research.md` — section per platform, raw observations with URLs, creator handles + follower counts, exact post copy where notable.

### Step 4 — Synthesize the master doc (60-90 min)

This is the deliverable. The raw docs are supporting evidence; this is the weaponized version.

Match the structure in `references/master-doc-structure.md`. Sections:

1. The Big Picture (+ The Core Insight)
2. Breaking News Hook
3. Emotional Segments (with this week's quotes)
4. Language Patterns + material/trust hierarchy
5. Customer Profile
6. Competitive Landscape (head-to-head table)
7. Brand Threats
8. Objection Handling (sourced from real audience replies)
9. Ad Copy Vault (20+ headlines pulled from real audience language)
10. Content Format Playbook
11. Influencer Targets (Tier 1/2/3)
12. Key Statistics
13. Platform-Specific Notes
14. Findings from Detailed Thread Analysis (3-5 deepest threads)

**Voice:** Direct, strategist tone. No fluff. No emojis. Every claim cites a source. Built to extract from, not to be entertained by.

### Step 5 — HTML report

Mirror `master-synthesis.md` into a designed HTML deliverable.

Visual reference: forest-green-accent editorial style works well — sticky top nav with anchor links, hero with brand label + compiled-on date pill, light surface cards with accent left-border for callouts, quote blocks with source attribution, tables for competitive landscape / influencer tiers / stats, mobile-responsive (max-width 1200px). Self-contained HTML — inline CSS, no external dependencies.

### Step 6 — Wrap

Output a 1-paragraph summary with:
- Folder path of the run
- The single biggest finding of the week (one sentence)
- 2-3 ad angle recommendations the brand owner can act on

Open the HTML in browser if running locally.

---

## Weekly Focus Rotation

To avoid the master doc becoming repetitive, rotate the deep-dive emphasis:

- **Week 1:** Reddit + core user persona subs
- **Week 2:** TikTok creators + Instagram influencers
- **Week 3:** Competitor messaging + news/regulatory
- **Week 4:** Brand-specific mentions audit + objection refresh

All weeks still touch every source — the rotation just controls where the most analytical depth goes.

---

## Quality Bar

- **Raw Reddit doc:** 2,000+ lines, 30+ threads scraped in full
- **Cross-platform doc:** 600+ lines, 15+ creators identified, 10+ news/study sources
- **Master synthesis:** 600+ lines, every claim sourced, real verbatim quotes throughout
- **Ad Copy Vault:** minimum 20 headline candidates pulled from real audience language

If any source returns thin signal that week, say so explicitly — don't pad.

---

## References

- `references/sources.template.md` — fillable template for subreddit list, creators, news outlets, competitors
- `references/master-doc-structure.md` — section-by-section template for the master synthesis
