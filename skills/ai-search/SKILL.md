---
name: ai-search
description: "When the user wants to be named and cited in AI answers, or asks whether ChatGPT, Gemini, Claude, Perplexity or Google's AI Overviews recommend them, who AI names instead, or which pages AI cites: AI search visibility, GEO or AEO, AI share of voice. Runs on TrustPager: it asks the assistants real buyer questions, reads each answer for whether the business is named, where, against which competitors and which sites are cited, checks AI Overviews on Google, and can repeat the check every week. By default ask for the website, the competitors and 3 to 6 buyer questions, say the cost, and run the first check. For classic keyword and backlink research, see ai-seo-tool. Needs the trustpager-setup skill first."
argument-hint: "[your website and competitors, e.g. \"acme.com.au vs rival.com.au, other.com.au\"]"
---

# AI Search

More and more buyers ask an AI assistant instead of searching. This skill finds out whether the assistants name
you, who they name instead, and which sites they trust when they answer, so you know where to show up.

- **AI Answers:** your buyer questions asked on ChatGPT, Claude, Gemini and Perplexity (with web search). Each
  answer is read for whether you are named, in what position, which competitors are named, and the sites it
  cites. You get a mention rate per assistant and share of voice against your competitors.
- **AI Overviews:** whether Google's AI Overview for a search mentions you (`seo_ai_visibility`, or the AI
  Overview row in `seo_serp_snapshot`).
- **AI Mentions:** how often AI answers mention a domain across many questions, and the pages they cite
  (`seo_ai_mentions`).
- **Weekly check:** your AI Prompts asked again every Monday, so you see the trend.

Everything is saved in your TrustPager workspace (Growth > Websites > your website > SEO > AI Answers). Every run
is saved, so opening it again is free.

## Before you start

Run the `trustpager-setup` skill first if the TrustPager MCP is not connected yet (a free trial is enough). Check
with `search_tools` for "AI answers": you should see `seo_llm_visibility`. Find the website's id with
`list_websites`.

## Default run

1. **Ask first:** their website and business name, 2 to 6 real competitors, and 3 to 6 questions a buyer would ask
   an assistant ("best emergency plumber in Wollongong", "who fixes blocked drains near Corrimal"). Write
   suggestions from what the business sells and where, and check them with the user.
2. **Save them:** `update_website_seo_settings` with `competitors`, `brand_terms`, `ai_prompts` and `ai_engines`
   (`chat_gpt`, `claude`, `gemini`, `perplexity`). Free.
3. **Say the cost, then run:** `seo_llm_visibility` with `website_id`, `brand`, `topics` (one question a line),
   `engines` and `competitors`. Start with `runs: 1`. One check asks at most 24 questions in all (questions times
   assistants times runs): with 4 assistants that is 6 questions.
4. **Report:** the mention rate on each assistant, share of voice against each competitor, the questions where a
   competitor is named and the business is not, and the sites those answers cite: that is the list of places to
   get mentioned (directories, review sites, local news, partner pages).
5. **Offer, do not start:** the weekly check (`update_website_seo_settings` with `weekly_ai_check: true`, charged
   every Monday), AI Overviews for their main searches, and `runs: 2` or `3` for a steadier rate.

## Rules

- **Money first.** The tool description gives the most a check can cost. Say it and get a yes.
- **Answers vary.** One run is a sample, not a verdict. Say so when the numbers are small.
- **Real buyer questions.** Ask what a customer would type, with the place in it for a local business, not the
  business's own name.
- **The weekly check is opt-in.** It is off until the user says yes to its cost.

## Next

- Keyword gaps, backlinks, rank tracking and the free Search Console wins: the `ai-seo-tool` skill.
- Want FinalPiece to set this up and run it with you? Book a free strategy session:
  https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session

---

Based on the ai-search skill in Graphed's open-source marketing-skills (MIT licence), rebuilt to run on
TrustPager.
