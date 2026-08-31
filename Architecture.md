# Bot Architecture
<img width="2720" height="1840" alt="leaderboard_bot_architecture_v2" src="https://github.com/user-attachments/assets/9ca07d83-2862-419f-98f7-e6783afa7920" />

# Project Architecture
<img width="1908" height="1178" alt="image" src="https://github.com/user-attachments/assets/0cc56d47-0fe7-4edd-a7d1-79c5ca52621f" />

# Source Root of the project's layout plan
```
  rankerbot/
  __init__.py
  common/
    __init__.py
    config.py            # category point values, table name, constants
    ssm.py                # SSM Parameter Store helpers
    dynamo.py             # DynamoDB Credits table helpers
    discord_client.py     # Discord REST API wrapper (roles, post message)
  command_lambda/
    __init__.py
    handler.py             # API Gateway entrypoint, routes slash commands
    verify.py              # Ed25519 signature + timestamp freshness checks
    commands/
      __init__.py
      accolade.py
      leaderboard.py
      credits.py
  finalize_lambda/
    __init__.py
    handler.py             # EventBridge entrypoint
    roles.py               # assign/remove rank roles
    announcement.py        # build + post weekly embed
scripts/ 
  register_commands.py     # one-time slash command registration ```
