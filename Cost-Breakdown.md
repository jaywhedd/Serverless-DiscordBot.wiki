<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Cost Breakdown</h1>

Service | Free tier | Expected usage | Cost
-- | -- | -- | --
Lambda | 1M requests + 400,000 GB-seconds/month, forever | Dozens–hundreds of invocations/month | $0
API Gateway | 1M requests/month free for 12 months | Same as Lambda | $0
DynamoDB | 25GB storage + 25 RCU/WCU always free | Small state table | $0
CloudWatch Logs | 5GB ingestion free/month | Minimal, hobby scale | $0
SSM Parameter Store | Standard tier always free | 1–2 parameters | $0
Secrets Manager | No free tier | 1–2 secrets (skip if using SSM) | ~$0.40–0.80/month


<p><strong>Estimated total: $0/month</strong>, using SSM Parameter Store instead of Secrets Manager.</p>
<p>The main cost risk isn't this project — it's leaving something like RDS or an ALB (from an earlier 3-tier app idea) running idle. Everything in this bot's architecture scales to zero when not in use.</p>
<p>Back to [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>