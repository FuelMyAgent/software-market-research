---
name: alternatives
description: List alternatives to a software product with likes, licenses and platforms, filtered for open source, free or self-hosted
argument-hint: <product or AlternativeTo link> [open source | free | self-hosted | platform]
---

Find software alternatives using the `software-alternatives` skill from this plugin for: $ARGUMENTS

Work out the product and the filters, and find the AlternativeTo slug as the skill's contract says; when it is a guess, say so and invite the user to paste the page. Defaults: 20 alternatives for one product, 12 each when comparing products, sponsored listings left out. Before the first paid run in this conversation, name the Actor or Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, and read the status message and summary record before saying that nothing was found. Check that the rows belong to the right product, apply the filters, say how many rows passed, and show the table with the fetched time and the Apify cost line. Say that likes and position are not a quality score. Name no winner. If the product is missing, ask for it.
