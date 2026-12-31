---
name: find-repos
description: Search GitHub repositories by keyword, language, topic, license and activity, with stars, license and last push
argument-hint: <what the project should do> [language] [license] [minimum stars] [active since <date>]
---

Search GitHub repositories using the `github-repo-search` skill from this plugin for: $ARGUMENTS

Work out the purpose, language, license, stars and activity limits, or the repository links to check. Always send the query and the cap (25 repositories by default). Never ask for, accept or send a GitHub token. Before the first paid run in this conversation, name the Actor or Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, and read the status message and summary record before saying that nothing was found. Show the table with stars, forks, open issues, language, license and last push, say that stars show popularity and not quality, and add the fetched time and the Apify cost line. If the purpose is missing, ask for it.
