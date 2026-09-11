# My First Few Build Steps

1. **Create the Discord application** - via the Discord Developer Portal, grab the Application ID, Public Key, and Bot Token
2. **Write the Lambda handler skeleton** - a Python Lambda that returns a PING response, required for Discord to accept the Interactions URL
3. **Implement Ed25519 signature verification** - validate every request is genuinely from Discord
4. **Set up API Gateway** - create the POST route pointing to the Lambda, used as the Interactions Endpoint URL
5. **Register a slash command** - e.g. `/accolade`, via a one-time script call to Discord's API
6. **Handle the command and respond** - parse the interaction, run the accolade/points logic, return a JSON response
7. **Add DynamoDB for state** - store weekly and lifetime credits per user
8. **Secure secrets** - move the bot token and public key into SSM Parameter Store
9. **Test end-to-end** - trigger commands in a test server, debug via CloudWatch Logs
10. **Add the weekly finalize Lambda** - triggered by an EventBridge cron rule, calculates final ranks and calls the Discord REST API to assign rank roles, then resets weekly credits
## Mock Discord Test
- Created a small bot test for project just see how it works a simple slash command called "PING" and bot should respond with "PONG", it worked now the bridges have been made i just need to add my specific bot logic of what i need to implemented

Back to [[Home]]