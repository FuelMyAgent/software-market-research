---
name: app-search
description: Search the App Store for iPad apps by keyword, or compare price, rating and version of known apps by country
argument-hint: <keyword | App Store links or IDs> [country] [number of apps]
---

Search App Store listings using the `app-store-research` skill from this plugin for: $ARGUMENTS

Work out whether this is a keyword search or a lookup of known apps, and the country (US by default). Say that only apps with iPad support come back. Always send the mode, the keywords or IDs, the country and the cap (20 apps by default). Before the first paid run in this conversation, name the Actor or Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, and read the status message and summary record before saying that nothing was found. Show the table with price, rating with number of ratings, genre, version and minimum OS, say that free means free to download, and add the fetched time and the Apify cost line. Never present the row order as a chart or keyword rank. If the keyword or app is missing, ask for it.
