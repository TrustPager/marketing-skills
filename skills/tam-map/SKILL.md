---
name: tam-map
description: "When the user wants a ranked list of businesses to target, or asks which accounts to call today, which leads show buying signals, or who fits their ideal customer: ICP scoring, buying signals, account-based prospecting for local and Australian businesses. Runs on TrustPager Cold Leads: it turns the user's website into an ideal customer profile, scores every lead A to D with reasons, watches for signals (hiring, news, new locations, contract wins and the user's own yes-or-no questions), and writes a daily Today list with the strongest signal and a draft opening line. Nothing is sent. By default ask for the website and who they sell to, build the profile, and say the cost before checking signals. For enriching a list column by column, see enrichment-tables. Needs the trustpager-setup skill first."
argument-hint: "[your website, e.g. \"https://acme.com.au\"]"
---

# TAM Map

Know which businesses to call today and why. TrustPager Cold Leads keeps your whole market of leads, scores each
one against your ideal customer, and watches for the moments that make a call land.

- **Ideal customer profile:** TrustPager AI reads your website and writes who you sell to: industries, states,
  business size, words that rule a lead out. You can change any of it.
- **Tiers:** every lead is scored A, B, C or D against the profile, with the reasons (right industry, a named
  person with a mobile, right state, right size). Free.
- **Signals:** for the leads that matter, TrustPager checks recent news, job ads (hiring means growth), new
  locations and contract wins, and your own questions about their website ("Do they offer finance?"). A yes only
  counts when the quote is really on their page. Each signal adds heat, and heat fades over 30 days.
- **Today:** the A and B leads with a fresh signal, hottest first, each with its strongest signal and a draft
  opening line. You decide who to call; nothing is sent.
- **Daily refresh:** switch it on and every morning new leads are tiered and the A and B leads are checked,
  inside a daily credit limit you set.

Everything is in your TrustPager workspace (Growth > Cold Leads) and reachable from your AI assistant.

## Before you start

Run the `trustpager-setup` skill first if the TrustPager MCP is not connected yet (a free trial is enough). Check
with `search_tools` for "ideal customer profile": you should see `cold_leads_build_icp`.

You need leads to score. If Cold Leads is empty, the `enrichment-tables` skill finds businesses by what they are
and where (`cold_leads_find_leads`).

## Default run

1. **Ask first:** their website and, in a sentence, who their best customers are. Then read any profile they
   already have with `cold_leads_get_icp` (free).
2. **Build the profile,** only when there is none: `cold_leads_build_icp` with `website` (a small charge; refused below 20 credits). Read
   it back with `cold_leads_get_icp` and check it with the user. Fix anything with `cold_leads_update_icp`
   (`icp` for industries, states, size and exclude words; `custom_signals` for up to 5 yes-or-no questions about a
   lead's website, each with a weight). Leads are re-tiered when the profile changes, so never change a profile
   that lists already being called depend on without the user's yes: show old against new and how many leads would
   move tier first.
3. **Say the cost, then check signals:** `cold_leads_check_signals` with a `list_id` and `tiers: ["A", "B"]`,
   or up to 50 `lead_ids`. It runs in the background inside `credit_limit`; follow it with
   `cold_leads_signals_status`. Leads checked in the last 7 days are skipped, and a paid step never runs twice
   for the same lead in that window.
4. **Report:** `cold_leads_today` gives the hottest leads with their signal and opening line. Give the top 5,
   each with why now and the line, and say it is a draft. `cold_leads_lead_signals` shows every signal on one
   lead.
5. **Offer, do not start:** the daily refresh (`cold_leads_update_icp` with `signals_daily: true` and a
   `signals_daily_credit_limit`). It spends every day: say the most it can spend and get a yes.

## Rules

- **Money first.** Building the profile, checking signals and writing opening lines cost credits; tiering and
  reading are free. `cold_leads_today` with `lines: false` is free.
- **Leave live lists alone.** Changing the profile re-sorts every list. Suggest changes; make them only on a yes.
- **Drafts only.** Opening lines are suggestions for a call or an email the user writes. Nothing is sent.
- **Australia first.** Industries and states are Australian; leads that are on the Do Not Call Register are
  handled by Cold Leads' own checks before any call.

## Next

- Enrich a list column by column (emails, mobiles, decision makers, AI research): the `enrichment-tables` skill.
- Want FinalPiece to set this up and run it with you? Book a free strategy session:
  https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session

---

Based on the tam-map skill in Graphed's open-source marketing-skills (MIT licence), rebuilt to run on TrustPager.
