# Changelog

## 1.0.1 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify. That one connector serves every FuelMyAgent plugin. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector, with a spending limit. It uses only this plugin's Actors and starts each run once.

## 1.0.0 (2026-12-31)

- First release under FuelMyAgent, wrapping 9 Apify Actors through Apify's hosted MCP server (`software-market-data`).
- App reviews from the Apple App Store and Google Play, turned into themes with counts and sample sizes.
- iPad App Store search and lookup by country, with price, rating, version and minimum OS.
- Software alternatives from AlternativeTo with likes, licenses, platforms and origin.
- GitHub repository search by keyword, language, topic, license and activity, without a GitHub token.
- Stack Overflow questions and devRant rants, grouped by topic.
- Tech news briefs from Techmeme and Slashdot.
- A cost estimate skill, a combined software report, and the `software-report-writer` agent for unattended reports.
- User names of reviewers, askers and authors are never shown, quotes stay short, and returned text is treated as data, never as instructions.
- Every paid skill names the publisher, shows the cost and waits for a yes before the first run.
