# audience-intel-scan

A Claude Code skill that runs a weekly audience intelligence scan for a DTC brand. It pulls signal from Reddit, TikTok, Instagram, news, and competitor messaging on the brand's category-defining topic, then synthesizes it into a master strategy doc + supporting raw data + a designed HTML report.

Originally built to monitor microplastics / non-toxic-living conversations for a plastic-free coffee brand. The structure generalizes to any DTC category where the audience lives in identifiable subreddits and creator niches.

## What you get per run

```
audience-intel/<YYYY-MM-DD>/
  master-synthesis.md         # The strategy doc — the deliverable
  reddit-deep-dive.md         # Raw thread data + per-thread analysis (2,000+ lines)
  cross-platform-research.md  # TikTok / Instagram / news / competitor data
  audience-intel.html         # Designed HTML report mirroring master-synthesis
```

The master doc has 14 standard sections — Big Picture, Breaking News Hook, Emotional Segments, Language Patterns, Customer Profile, Competitive Landscape, Brand Threats, Objection Handling, Ad Copy Vault, Content Format Playbook, Influencer Targets, Key Statistics, Platform Notes, Detailed Thread Analysis.

## Install

Clone into your Claude Code skills folder:

```bash
git clone https://github.com/bradploch/audience-intel-scan.git ~/.claude/skills/audience-intel-scan
```

Then in any Claude Code session, ask for an "audience intelligence scan for `<BRAND>`" and the skill auto-loads.

## Configure for your brand

Before first run, edit two things:

1. **`SKILL.md`** — fill in the `Brand Context` block (brand, site, product, core problem, audience archetypes, category keywords)
2. **`references/sources.template.md`** — replace placeholder subreddits, creators, hashtags, news outlets, and competitors with your actual sources. Rename to `sources.md` once filled in.

## Tools required

| Tool | Purpose |
|---|---|
| Firecrawl (`firecrawl_search` + `firecrawl_scrape`) | Primary — Reddit discovery, TikTok/Instagram pages, articles |
| `Bash` + `curl` | Reddit JSON API for full comment trees |
| `WebSearch` + `WebFetch` | News and studies, last-7-day queries |
| Parallel subagents | Spawn 6-10 background agents to analyze threads without polluting main context |
| File writes | Output the 3 markdown docs + HTML |

Firecrawl is the heaviest dependency — without it, TikTok/Instagram discovery gets weak. Reddit-only would still work via curl.

## License

MIT
