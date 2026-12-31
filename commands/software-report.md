---
name: software-report
description: Build a software market report on an app, product or developer tool (reviews, alternatives, repositories, developer questions) and save it as Markdown and CSV
argument-hint: <app, product or tool> [vs <competitor>, ...] [country] [budget in USD]
---

Build a software market report for: $ARGUMENTS

Plan the parts with this plugin's skills and use only those that fit: reviews with the `app-review-analysis` skill, listings with the `app-store-research` skill, competitors with the `software-alternatives` skill, open-source projects with the `github-repo-search` skill, developer questions with the `developer-questions` skill, and current headlines with the `tech-news` skill only when asked. Show the run plan as a table (part, Actor, rows, runs, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes. The yes covers exactly those runs up to that total; never exceed the budget the user gives. After the runs finish, write `software-report-<subject>-<YYYY-MM-DD>.md` (summary, one section per part with sample sizes, what was not covered, fetched times, Apify cost) and one `software-<kind>-<subject>-<YYYY-MM-DD>.csv` per part in the working folder, or as downloadable files in chat. Keep user names out of every file and quotes short. Finish with the key findings and the file paths. For an unattended or scheduled report, hand the approved plan and budget to the `software-report-writer` agent. If the subject is missing, ask for it.
