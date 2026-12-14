---
name: trustpager-setup
description: "Use before any other skill in this repo, or when a TrustPager tool is missing, the connector is not set up, or the user has no TrustPager account. Connects the agent to the user's TrustPager workspace (one account for SEO data, lead data, AI models, email, calls and hosting, billed in credits, so no vendor keys), checks the connection, and explains credits. Also /trustpager-setup."
---

# Set up TrustPager

Every skill in this repo runs on a TrustPager workspace. TrustPager is the account that holds the data, pays the
suppliers and keeps the results: one connection, no vendor keys, everything billed in TrustPager credits and saved
in the workspace so the team sees it too.

## 1. Does the user have a workspace?

Ask. If not, send them to the free trial (no card needed):

https://app.trustpager.com/auth?signup&utm_source=github&utm_medium=skills&utm_campaign=marketing-skills

The trial comes with credits to try every skill. Wait until they say they are in.

## 2. Connect the agent

The TrustPager connector is an MCP server. The address is under **Set up AI Access** on the AI Access settings
page of their workspace (https://app.trustpager.com/settings/ai-access, workspace admins) and looks like
`https://connect.trustpager.net/<workspace>/mcp`.

- **Claude Code:** `claude mcp add --transport http trustpager https://connect.trustpager.net/<workspace>/mcp`,
  then `/mcp` and sign in once in the browser.
- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the address, sign in.
- **Codex, Cursor, Windsurf, Gemini CLI:** add it as a remote HTTP MCP server with the same address.

Sending, deleting and other risky actions wait in the workspace's Approvals list
(https://app.trustpager.com/work/approvals) until a person approves them, unless the user changes that.

## 3. Check it

Call `search_tools` with "seo" (or `describe_resource` for `seo-research`). Tools that start with `seo_`,
`cold_leads_`, `marketing_`, `studio_` and `meta_ads_` mean it works. If nothing comes back, the connection is
not signed in: run `/mcp` again.

## 4. Credits

Every paid lookup shows its cost in credits before it runs over about 10 credits, and the skills say the cost
and wait for a yes. A saved run opens again for free. Top up on Settings, Billing.

## Want it done for you?

FinalPiece (the team behind TrustPager) sets these up with your business and runs them with you. Book a free
strategy session: https://app.trustpager.com/book/finalpiece-ai/free-business-strategy-session
