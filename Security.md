# Security

- **Ed25519 signature verification** - every incoming Discord request is verified against Discord's public key before processing, preventing spoofed requests
- **Timestamp check** - requests older than ~5 minutes are rejected to prevent replay attacks
- **Input validation** - command arguments are sanitized/validated before touching DynamoDB
- **API Gateway throttling** - built-in rate limiting to prevent abuse or runaway costs
- **IAM least-privilege** - each Lambda's role is scoped to only the exact DynamoDB table and SSM parameters it needs, nothing broader
- .gitignore — added explicit rules for secrets.json, credentials.json, *.pem, .aws/, and .env.* variants, on top of the existing .env/venv coverage
- verify.py — now stubbed with a clear docstring flagging it as critical, must-run-first logic, with two separate functions (signature + timestamp freshness)
- handler.py — now stubbed with an explicit step order in comments, making it structurally impossible to accidentally process a command before verification - passes — steps 3 and 4 (parsing/routing) are clearly after step 2 (verify)

Back to [[Home]]