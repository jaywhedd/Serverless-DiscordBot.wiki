# Bot Architecture
<img width="2720" height="1840" alt="leaderboard_bot_architecture_v2" src="https://github.com/user-attachments/assets/9ca07d83-2862-419f-98f7-e6783afa7920" />

# Project Architecture
<img width="1908" height="1178" alt="image" src="https://github.com/user-attachments/assets/0cc56d47-0fe7-4edd-a7d1-79c5ca52621f" />

# Source Root of the project's layout plan
```
  Serverless-DiscordBot/
├─ rankerbot/
│  ├─ __init__.py
│  ├─ command_lambda/          # Command Lambda (API Gateway → Discord interaction handler)
│  │  ├─ handler.py            #   entrypoint: signature check, PING handshake, command routing
│  │  ├─ verify.py             #   Ed25519 signature + timestamp freshness verification
│  │  └─ command/
│  │     ├─ accolade.py        #   /accolade
│  │     ├─ credits.py         #   /credits
│  │     └─ leaderboard.py     #   /leaderboard
│  ├─ finalize_lambda/         # Finalize Lambda (EventBridge weekly cron)
│  │  ├─ handler.py            #   entrypoint: snapshot, resume, orchestrate weekly reset
│  │  ├─ announcement.py       #   builds/posts the winner embed
│  │  └─ roles.py              #   removes/assigns rank roles
│  └─ common/
│     ├─ config.py             #   constants, accolade categories, param paths
│     ├─ discord_client.py     #   Discord REST API wrapper (bot token auth, 429 retries)
│     ├─ dynamo.py             #   DynamoDB access (Credits + DailyAccolades)
│     └─ ssm.py                #   secrets fetched from SSM Parameter Store
├─ scripts/
│  └─ register_commands.py     # one-off slash-command registration helper
├─ tests/                      # pytest test suite for all modules/behaviours
├─ requirements.txt
├─ LICENSE                     # MIT
└─ README.md
