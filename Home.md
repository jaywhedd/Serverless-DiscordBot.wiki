<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Discord Leaderboard Bot — AWS Cloud Engineering Project</h1>
<p>A serverless Discord bot on AWS where users award each other accolades that build weekly and lifetime credit totals. Built with Python, Lambda, API Gateway, DynamoDB, and EventBridge — command-driven interactions run through API Gateway, while a weekly scheduled job finalizes the leaderboard and automatically assigns rank roles (#1, #2, #3) via the Discord API. Runs entirely within AWS free tier.</p>
<h2>What it does</h2>
<p>Users give each other accolades (e.g. "MVP", "Most Kills") worth different point values. Points accumulate as weekly and lifetime credits. At the end of each week, an automated job calculates final standings and assigns rank roles to the top users, then resets the weekly count for the next cycle.</p>
<h2>Why this design</h2>
<p>Two separate Lambda trigger types are used — API Gateway for real-time commands, and EventBridge for the weekly scheduled job — to demonstrate a fuller range of event-driven AWS patterns than a single-trigger bot would. Finalizing ranks only once a week (rather than after every accolade) keeps DynamoDB usage and Discord role-thrashing to a minimum.</p>
<h2>Commands</h2>

Command | Description
-- | --
/accolade @user category | Award points to a user based on the accolade category
/leaderboard | View current mid-week standings
/credits @user | Check a user's weekly and lifetime totals


<h2>Architecture</h2>
<p><strong>Command path:</strong> Discord → API Gateway → Command Lambda (verifies request, awards points) → DynamoDB</p>
<p><strong>Weekly finalize path:</strong> EventBridge (weekly cron) → Finalize Lambda (queries DynamoDB, calculates ranks) → Discord REST API (assigns #1/#2/#3 roles) → DynamoDB (resets weekly credits)</p>
<p><strong>Supporting services:</strong> IAM (least-privilege roles), SSM Parameter Store (bot token + public key), CloudWatch Logs (both Lambdas)</p>
<h2>Data model</h2>
<p>DynamoDB table keyed by <code>user_id</code>, storing:</p>
<ul>
<li><code>username</code></li>
<li><code>weekly_credits</code></li>
<li><code>lifetime_credits</code></li>
<li><code>guild_id</code></li>
<li><code>current_rank_role</code></li>
</ul>
<p>A Global Secondary Index sorted by <code>weekly_credits</code> supports fast leaderboard and rank queries.</p>
<h2>Tools &amp; setup</h2>
<p><strong>Required</strong></p>
<ul>
<li>Python 3.11+, pip / venv, AWS CLI v2</li>
<li>boto3, PyNaCl, requests</li>
<li>Lambda, API Gateway, IAM, CloudWatch Logs</li>
<li>Discord account + test server, Discord Developer Portal access</li>
<li>Git</li>
</ul>
<p><strong>Optional</strong></p>
<ul>
<li>AWS SAM CLI — local build/test/deploy</li>
<li>python-dotenv — local env vars</li>
<li>DynamoDB, SSM Parameter Store — only once state/secrets are added</li>
<li>Postman or curl — manual endpoint testing</li>
</ul>
<h2>Cost</h2>
<p>Estimated at <strong>$0/month</strong>, using SSM Parameter Store instead of Secrets Manager (which charges ~$0.40/secret/month). Lambda, API Gateway, DynamoDB, and CloudWatch Logs all stay within AWS free tier limits for a project at this scale.</p>
<h2>Security considerations</h2>
<ul>
<li>Ed25519 signature verification on every incoming Discord request</li>
<li>Timestamp check to reject stale/replayed requests</li>
<li>Input validation on command arguments before touching DynamoDB</li>
<li>API Gateway throttling to prevent abuse</li>
<li>IAM least-privilege — each Lambda's role is scoped to only the resources it needs</li>
</ul>
<h2>Known scope limits / stretch goals</h2>
<ul>
<li>Accolades are given manually via <code>/accolade</code> — no automated game-stat tracking. Live game API integration (e.g. tracking actual in-game kills) is noted as a future enhancement, out of scope for the initial build.</li>
<li>Rank roles are finalized once a week rather than updated live after every accolade, to minimize DynamoDB calls and avoid role-thrashing mid-week.</li>
<li>Infrastructure as Code (Terraform) is planned as a second pass after the manual/SAM-built version works, to additionally demonstrate reproducible infrastructure.</li>
</ul>
<h2>Pages</h2>
<ul>
<li>[[Build Steps]]</li>
<li>[[Architecture Diagram]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>