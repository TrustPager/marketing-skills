---
name: enrichment-tables
description: "When the user wants to build or enrich a list of businesses, or asks for owner emails, mobiles, decision makers, company facts or AI research on every row: a Clay alternative for local and Australian businesses, a prospect list with columns that fill themselves, CSV export. Runs on TrustPager Cold Leads: find businesses by what they are and where, put them on a list, add columns (find email, find mobile, find decision maker, company facts, AI research, a yes-or-no question, a first line), run a column over the list and export it. By default ask who they want to reach and where, price a small search of 10 to 20 businesses, and on a yes build the list with a few columns. For scoring a whole market and buying signals, see tam-map. Needs the trustpager-setup skill first."
argument-hint: "[who and where, e.g. \"plumbers in Wollongong\" | a website to research]"
---

# Enrichment Tables

A list of businesses where each column fills itself: find them, then add the facts you need to reach them.

- **Find leads:** search by what a business is and where (any words and a place, Australia), with filters such
  as star rating, has a website, has an email. You only pay for businesses added that can be reached.
- **Lists:** put leads on a list by hand, or give the list rules (industry, state, postcodes, has a person, email
  or phone) and it fills itself.
- **Columns:** each runs once per lead and keeps its answer:
  - `find_email`: the owner's or a named person's email.
  - `find_mobile`: a mobile number already found for the lead (free).
  - `find_decision_maker`: the owner, director or manager by name.
  - `company_facts`: staff count and other facts from their website.
  - `ai_research`: your question about their website, answered by TrustPager AI.
  - `yes_no`: a yes-or-no question; a yes only counts when the quote is really on their page.
  - `first_line`: a draft opening line for that business.
  A contact already on the lead costs nothing.
- **Export:** the whole table as CSV.

Everything is in your TrustPager workspace (Growth > Cold Leads) and reachable from your AI assistant.

## Before you start

Run the `trustpager-setup` skill first if the TrustPager MCP is not connected yet (a free trial is enough). Check
with `search_tools` for "list columns": you should see `cold_leads_add_column`.

## Default run

1. **Ask first:** who they want to reach and where ("plumbers in Wollongong", "mortgage brokers in Perth").
2. **Price it:** `cold_leads_find_leads_price` for 10 to 20 businesses. Say the most it can cost.
3. **On a yes, find them:** `cold_leads_find_leads` with the words, the place and `how_many`.
4. **Make a list:** `cold_leads_create_list` with a name, then `cold_leads_add_to_list` with the lead ids (or give
   the list rules so matching leads join it by themselves).
5. **Add 2 or 3 columns:** `cold_leads_add_column` with a `kind` (and a `prompt` for `ai_research` and
   `yes_no`). A good start is `find_decision_maker`, `find_email` and one `yes_no` question that matters to the
   user ("Do they do commercial work?").
6. **Run them:** `cold_leads_run_column` per column. It runs in the background over up to 1,000 leads on the list.
   Read the table with `cold_leads_list_table`.
7. **Report and hand over:** what each column found, how many leads now have a person, an email and a mobile,
   and `cold_leads_export_list` for the CSV (it returns the file name and the CSV text: save `csv` as that file).

## Rules

- **Money first.** Finding leads, emails, decision makers and AI answers cost credits (1 credit is A$0.001).
  Price the search first; start with 10 to 20 rows, not hundreds.
- **A changed prompt re-runs.** Editing a column's prompt sets its answers back to pending; the next run pays for
  them again.
- **Calling rules apply.** Cold Leads checks numbers against the Do Not Call Register before any call.

## Next

- Score the whole market and see who to call today: the `tam-map` skill.
- Want FinalPiece to set this up and run it with you? Book a free strategy session:
  https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session

---

Based on the enrichment-tables skill in Graphed's open-source marketing-skills (MIT licence), rebuilt to run on
TrustPager.
