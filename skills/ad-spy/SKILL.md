---
name: ad-spy
description: "When the user wants to track competitors' ads, or asks what ads a rival is running, which hooks and angles they test, or where their own messaging has gaps: competitor ad research, an ad swipe file, positioning gaps. Runs on TrustPager: it pulls a competitor's running Google, Facebook and Instagram ads, tags each ad's hook, angle and offer with TrustPager AI, and sets them against the problems your own customers describe, so you see what nobody in your market is saying yet. By default ask which competitors they know, add the businesses that advertise hardest to the same customers, estimate how many ads each runs, and pull the ones that earn it through the TrustPager MCP. Needs the trustpager-setup skill first."
argument-hint: "[competitor, competitor, ...]"
---

# Ad Spy

Most ad spy tools only help you copy. This one also shows what nobody in your market is saying yet.

- **Competitor ads:** add a competitor and TrustPager looks up the ads it is running now: Google search and
  YouTube ads (from Google's ads transparency) and Facebook and Instagram ads (from the public Meta Ad Library).
  Each ad is saved with its words, picture or video, button and landing page. Ads that stop running are marked
  stopped, and `days_running` shows how long each one has been live: an ad still running after weeks is usually
  one that works.
- **Tags:** TrustPager AI reads every ad with words and writes its hook (the line that stops the scroll), its
  angle, its offer, a few tags, and which of your Pain Points it speaks to.
- **Positioning gaps:** your Pain Points are the problems your own customers describe on your calls, in their
  own words (TrustPager reads your recorded calls for them). The gaps report sets each one against your
  competitors' running ads. A pain point your customers keep raising that no competitor ad mentions is open
  ground for your ads.
- **Check Daily:** switch it on for a competitor and its ads are looked up every morning.

Everything is in your TrustPager workspace (Growth > Marketing > Plan > Competitors) and reachable from your AI
assistant through the TrustPager MCP. Lookups and AI tagging are paid in TrustPager credits; reading what was
saved is free.

## Before you start

Run the `trustpager-setup` skill first if the TrustPager MCP is not connected yet (a free trial is enough). Check
with `search_tools` for "competitor ads": you should see `pull_competitor_ads`.

## 1. Set it up

Ask which competitors the user knows of, and add 2 to 4 more candidates: the businesses that advertise hardest to
the same customers, big category players included. Who spends on ads matters more here than who sells the same
thing: a look-alike running two ads teaches little.

For each candidate:

1. `add_marketing_competitor` with `name`, `website` (needed for Google ads) and, when known, `facebook_page`
   (the page address or name; without it the Ad Library is searched by the business name).
2. `pull_competitor_ads` with `estimate_only: true`: it says how many ads they run and the most a pull could cost.
   Tell the user both.
3. On their yes, pull the ones that run the most ads, Google first (cheap), then Facebook and Instagram for the
   few that earn it. Leave a competitor with only a handful of ads at the estimate. Google ads take about a minute, Facebook and Instagram ads a few
   minutes, then tagging runs.

While it runs, `list_marketing_competitors` shows `looking_up` for each competitor still being read.

## 2. Read what came back

- `list_competitor_ads` with `competitor_id`: every running ad, newest first, with `days_running`, the ad text,
  hook, angle, offer and the Pain Points it speaks to. Filter with `platform`, `status` (running, stopped, all),
  `pain_point_id` or `search`.
- `get_competitor_ad_gaps`: your Pain Points against the running ads, open gaps first, plus the angles
  competitors use most.

Reply with: each competitor and how many ads it runs on each platform, its 3 longest running ads with their hook
and angle, the angles the market leans on, and the top 3 open gaps with the pain point in your customers' words.

If the workspace has no Pain Points yet, say so: they come from recorded calls
(`start_marketing_pain_point_scan`) or can be added by hand (`add_marketing_pain_point`). Without them the gaps
report has nothing to set the ads against.

## 3. Keep it running

Offer, do not start: `update_marketing_competitor` with `tracking: true` looks the competitor's ads up every
morning and charges the workspace each day. Turn it on only after the user says yes to the daily cost.

## What it costs

Looking up ads is charged for what is actually read: a Google lookup is a few credits, Facebook and Instagram
ads scale with how many ads are read (`limit`, 5 to 100, default 50). Tagging is charged by the AI reading.
`estimate_only` always shows the most a pull could cost before anything is spent.

## Next

- Score your leads and see who to call today: the `tam-map` skill. Know where you rank against these competitors: the `ai-seo-tool` skill.
- Want FinalPiece to set this up and run it with you? Book a free strategy session:
  https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session

---

Based on the ad-spy skill in Graphed's open-source marketing-skills (MIT licence), rebuilt to run on TrustPager.
