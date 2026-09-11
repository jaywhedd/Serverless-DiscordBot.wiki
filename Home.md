# Discord Leaderboard Bot - AWS Cloud Engineering Project

A serverless Discord bot on AWS where users award each other accolades that build weekly credit total. Built with Python, Lambda, API Gateway, DynamoDB, and EventBridge with command-driven interactions run through API Gateway, while a weekly scheduled job finalizes the leaderboard and automatically assigns rank roles (#1, #2, #3) via the Discord API. Runs entirely within AWS free tier.
ex.- The bot does not have a limited pool of credits.

- Credits are generated when an accolade is awarded.

- Each accolade has a configured value:

  - MVP: 10 credits
  - Play of the game: 8 credits
  - Team Player: 3 credits


## Overview

Users give each other accolades (e.g. "MVP", "Most Kills") worth different point values. Points accumulate as weekly credits. At the end of each week, an automated job calculates final standings and assigns rank roles to the top users, then resets the weekly count for the next cycle.

Two separate Lambda trigger types are used such as API Gateway for real-time commands, and EventBridge for the weekly scheduled job to demonstrate a fuller range of event-driven AWS patterns than a single-trigger bot would.

## Pages

- **[[Architecture]]** - system design, the two data flows (command path and weekly finalize path), and the DynamoDB data model
- **[[Commands]]** - the bot's slash commands and what each one does
- **[[Tools & Setup]]** - required and optional tools, libraries, and AWS services needed to build this
- **[[Cost Breakdown]]** - expected AWS free tier usage and monthly cost estimate
- **[[Security]]** - validation and security measures protecting the bot
- **[[Build Steps]]** - step-by-step build order from Discord app creation to deployment
- **[[Scope & Stretch Goals]]** - what's intentionally out of scope for v1, and planned future enhancements
- **[[Diary Log]]** - a running build log/diary of progress
- **[[Planning]]** - Link to miroboard with the plans of how I broke down the project