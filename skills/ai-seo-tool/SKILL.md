---
name: ai-seo-tool
description: "When the user wants keyword research, backlinks, rank tracking or an SEO audit, or asks what a competitor ranks for, which keywords or links they are missing, why a page won't rank, or where they show on Google Maps: an Ahrefs or Semrush alternative, keyword gap, link gap, local rank grid, SEO through their AI assistant. Runs on TrustPager: site explorer, keyword research, a scored keyword gap shortlist, SERP checks with the link barrier, backlinks, link gap, AI mentions, a Google Maps grid, daily rank tracking, a weekly audit with page speed scores, and free wins from their own Google Search Console. By default ask for the website, read the free Search Console wins, find who really holds page 1 for their main searches, then run the keyword gap against the strongest of those and give the shortlist. Say the cost before any paid run. For being named in AI answers, see ai-search. Needs the trustpager-setup skill first."
argument-hint: "[your website and competitors, e.g. \"acme.com.au vs rival.com.au, other.com.au\" | a keyword to research]"
---

# AI SEO Tool

Keyword research, competitor gaps, backlinks, rank tracking and site audits, run from your AI assistant and kept in
your TrustPager workspace (Growth > Websites > your website > SEO). Every run is saved, so opening it again is free.

- **SEO Wins (free):** from your own Google Search Console: searches you already show for on page 2 (the
  quickest wins), searches that lost clicks, your own pages competing for the same search, and your top pages.
- **Site Explorer:** any domain's estimated traffic, the keywords it ranks for, its top pages, the sites it
  competes with, its backlink strength and what it is built with.
- **Keyword Gap:** keywords your competitors win and you do not, with their brand names and general sites
  (YouTube, Reddit, Wikipedia) left out, scored for how well each fits your business, and the strongest checked
  for their link barrier: how many linking sites the weakest page 1 result has. You get a ranked shortlist of 20.
- **Research:** keyword research, SERP snapshots (with AI Overview and People Also Ask), backlinks, backlink
  history, a link gap (sites that link to competitors and not to you), and AI mentions (where AI answers name a
  domain).
- **Local Grid:** your Google Maps position across a grid of points around your business.
- **Keyword Lists:** save keywords from any run, refresh their numbers, send them to the rank tracker.
- **Repeat checks:** daily rankings, a weekly audit with page speed scores, a weekly AI answers check. All off
  until you turn one on.

## Before you start

Run the `trustpager-setup` skill first if the TrustPager MCP is not connected yet (a free trial is enough). Check
with `search_tools` for "keyword gap": you should see `seo_keyword_gap`.

Every SEO tool works on one of your TrustPager websites. Find its id with the websites tools (`list_websites`).
If the user has no website in TrustPager yet, they can add their existing one by its domain.

## Default run

1. **Ask first:** their website, the country they sell in (Australia by default) and, for a local business, the
   town. Ask which competitors they know of, but do not run anything against them yet.
2. **Free wins first:** `get_website_seo_insights`. If Search Console is not linked, say it is free data they
   should connect (`set_up_website_search_console`), and carry on.
3. **Find who really wins the searches:** pick 5 to 8 searches their customers type (mix the ones Search Console
   shows with what they sell). Say the cost, then run `seo_serp_snapshot` on each and count which domains hold
   page 1. Leave out giant general sites, directories and forums. Check the top 3 or 4 with `seo_site_overview`
   for real traffic. The competitors for SEO are the businesses that rank, not the ones that sell the same
   thing: a look-alike that ranks for nothing gives an empty gap. Tell the user who ranks, including any they
   had not named.
4. **Save the settings** so every later run and repeat check uses them: `update_website_seo_settings` with those
   `competitors`, `brand_terms` (their business names and nicknames) and `location`. Free.
5. **Keyword Gap:** say the cost (the tool description gives the most it can cost), and on a yes run
   `seo_keyword_gap` with `competitors`, `website_id` and `about` (what they sell and to whom, in a sentence: it
   decides which keywords fit). Run it against the 2 strongest from step 3; fewer competitors cost less.
6. **Report:** the 5 keywords to go after first and why (searches, difficulty, fit, what page 1 needs), the 5
   best Almost There searches, any Lost Clicks, and any Competing Pages to fix.
7. **Offer, do not start:** saving the shortlist to a list (`create_seo_keyword_list` with `from_run_id`, free),
   tracking it (`seo_track_keywords`), the daily rank check and weekly audit (`update_website_seo_settings`
   switches), a link gap, and the Local Grid for a business with a Google Maps listing. Each repeat check costs
   every time it runs: say so and get a yes. A full site audit is a bigger spend: offer it, do not start with it.

## Tools

| Job | Tool |
|---|---|
| Free wins from Search Console | `get_website_seo_insights` |
| Settings and repeat checks | `get_website_seo_settings`, `update_website_seo_settings` |
| A domain's whole picture | `seo_site_overview` |
| Keyword ideas | `seo_keyword_research` |
| Scored keyword gap | `seo_keyword_gap` |
| One competitor's keywords | `seo_competitor_gap` |
| Page 1 for a keyword | `seo_serp_snapshot` |
| Backlinks and their history | `seo_backlinks`, `seo_backlink_links`, `seo_backlink_history` |
| Link gap | `seo_link_gap` |
| AI mentions of a domain | `seo_ai_mentions` |
| Google Maps grid | `seo_local_grid` |
| Rank tracking | `seo_track_keywords`, `seo_check_rankings`, `seo_list_rankings` |
| Site audit | `seo_run_site_audit` (with `lighthouse: true` for speed scores) |
| Keyword lists | `create_seo_keyword_list`, `add_keywords_to_seo_list`, `refresh_seo_keyword_list` |
| Saved runs | `seo_list_runs`, `seo_get_run` (free) |

## Rules

- **Money first.** Every paid tool says in its description the most it can cost. Say it before the run and get a
  yes. A saved run opens free with `seo_get_run`: never run it again to read it.
- **Big runs come back in parts.** When an answer says some details were left out, read them with `seo_get_run`:
  `source` for one kind of row, `include_raw` for the details, `limit` and `offset` to page.
- **The Local Grid runs in the background.** It answers at once with a `run_id`; read the grid with `seo_get_run`
  a minute or two later. It is charged only when it is ready.
- **Repeat checks are opt-in.** All three are off for a new website.
- **Small first.** Track 10 to 20 keywords, not hundreds.
- **Competitors are the businesses that rank.** Choose them from page 1 of the searches that matter, not from who
  sells the same thing. Leave general sites, directories and forums out; they make the gap noise.
- **Cheapest first.** Free data (Search Console, saved runs), then page 1 snapshots, then the deep paid checks
  (keyword gap, link gap, audit) on the few that earn it.
- **Say where a number comes from.** Search Console numbers are the site's real numbers; traffic for other
  domains is an estimate.

## Next

- Being named in ChatGPT, Gemini, Claude and Perplexity answers: the `ai-search` skill.
- Want FinalPiece to set this up and run it with you? Book a free strategy session:
  https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session

---

Based on the ai-seo-tool skill in Graphed's open-source marketing-skills (MIT licence), rebuilt to run on
TrustPager.
