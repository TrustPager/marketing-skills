# Marketing Skills for AI Agents

Skills that let your AI agent do marketing work, not only give advice. Your agent finds the keywords you are close
to winning, checks where ChatGPT and Google's AI name you, watches your competitors' ads, builds lead lists with
the right person to call, and sets up the follow-up. Works with Claude Code, Claude on the web, OpenAI Codex,
Cursor, Windsurf, Gemini CLI and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built by [TrustPager](https://trustpager.com?ref=marketingskills&utm_source=github&utm_medium=skills&utm_campaign=marketing-skills).
The skills run on your TrustPager workspace through its MCP server: one account for search data, ad libraries,
business lookups, AI and your CRM, paid in TrustPager credits, so your agent needs no other keys.
[Start a free trial](https://app.trustpager.com/auth?signup&ref=marketingskills&utm_source=github&utm_medium=skills&utm_campaign=marketing-skills).

Want this set up and run with your team? FinalPiece, the team behind TrustPager, sets it up with you.
[Book a free strategy session](https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session).

**Contributions welcome.** Have a skill to add or a fix for one? Open a pull request.

## What are Skills?

Skills are markdown files that give an AI agent the knowledge and the steps for one job. Add them to your agent,
and it sees when you ask for a marketing task and follows the right skill.

These skills go one step further than advice. Each one drives a real feature in your TrustPager workspace, so the
work your agent does is saved where your team can see it, on screens as well as in chat, and keeps running when
the chat is closed (daily rank checks, competitor ads every morning, new leads every week).

## How the skills work together

Every skill uses the same base: the TrustPager MCP server. Connect it once with the `trustpager-setup` skill and
every other skill can use it.

<pre align="center">
                  ┌────────────────────────────────────────┐
                  │        TrustPager MCP server           │
                  │ (search data, ad libraries, business   │
                  │  lookups, AI, your CRM: every skill)   │
                  └───────────────────┬────────────────────┘
                                      │
        ┌──────────────────┬──────────┴───────┬──────────────────┐
        ▼                  ▼                  ▼                  ▼
  ┌────────────┐     ┌────────────┐     ┌────────────┐     ┌────────────┐
  │   SEO &    │     │   Ads &    │     │ Outbound & │     │   Setup    │
  │ AI search  │     │  creative  │     │   leads    │     │            │
  ├────────────┤     ├────────────┤     ├────────────┤     ├────────────┤
  │ai-seo-tool │     │ad-spy      │     │tam-map     │     │trustpager- │
  │ai-search   │     │            │     │enrichment- │     │ setup      │
  │            │     │            │     │ tables     │     │            │
  └────────────┘     └────────────┘     └────────────┘     └────────────┘

            Skills hand work to each other:
              ai-seo-tool <-> ai-search
              ad-spy -> your own ads
              tam-map -> enrichment-tables -> your calls and emails
</pre>

## Available skills

<!-- catalog:start -->
| Skill | What it does |
|---|---|
| [trustpager-setup](skills/trustpager-setup/SKILL.md) | Connects your agent to TrustPager (free trial), checks it works, and explains credits. Run it first. |
| [ad-spy](skills/ad-spy/SKILL.md) | Pulls your competitors' running Google, Facebook and Instagram ads, tags each one's hook, angle and offer, and shows the customer problems none of them talk about. |
| [ai-seo-tool](skills/ai-seo-tool/SKILL.md) | Keyword research, a scored keyword gap shortlist, backlinks, link gap, a Google Maps grid, rank tracking, site audits and free wins from your own Google Search Console. |
| [ai-search](skills/ai-search/SKILL.md) | Asks ChatGPT, Claude, Gemini and Perplexity your buyers' questions and shows whether they name you, who they name instead, and which sites they cite. |
| [tam-map](skills/tam-map/SKILL.md) | Turns your website into an ideal customer profile, scores every lead A to D, watches for buying signals and gives you a daily list of who to call and why. |
| [enrichment-tables](skills/enrichment-tables/SKILL.md) | Finds local businesses and fills a list column by column: decision makers, emails, mobiles, company facts, AI research and first lines, then exports CSV. |
<!-- catalog:end -->

## Install

**Claude Code** (plugin marketplace):

```bash
/plugin marketplace add TrustPager/marketing-skills
/plugin install marketing-skills@trustpager
```

**Any agent:** copy the `skills/` folder into your agent's skills folder (for Claude Code, `~/.claude/skills/`),
then ask your agent to "set up TrustPager".

## Contributing

1. Fork the repo and make a branch.
2. One skill per folder: `skills/<name>/SKILL.md`, with a `name` and a `description` that says when to use it.
3. A skill calls TrustPager MCP tools by name. Check every tool name with `search_tools` before you write it down.
4. Open a pull request with what the skill does and how you tested it.

## Licence

MIT. Some skills are based on [Graphed's marketing-skills](https://github.com/graphed-inc/marketing-skills)
(MIT, Copyright (c) 2026 Graphed Inc.), rebuilt to run on TrustPager. See [LICENSE](LICENSE).
