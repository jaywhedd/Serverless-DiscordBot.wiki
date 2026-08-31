# Security

- **Ed25519 signature verification** — every incoming Discord request is verified against Discord's public key before processing, preventing spoofed requests
- **Timestamp check** — requests older than ~5 minutes are rejected to prevent replay attacks
- **Input validation** — command arguments are sanitized/validated before touching DynamoDB
- **API Gateway throttling** — built-in rate limiting to prevent abuse or runaway costs
- **IAM least-privilege** — each Lambda's role is scoped to only the exact DynamoDB table and SSM parameters it needs, nothing broader

Back to [[Home]]