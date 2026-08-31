# Scope & Stretch Goals

## Out of scope for v1

- **Automated game-stat tracking** - accolades are given manually via `/accolade` rather than pulled from live game data (e.g. actual kill counts). Automating this would require game API integration and linking Discord accounts to game accounts, which is a separate project on its own given the timeline.
- **Live rank role updates** - rank roles are finalized once a week rather than recalculated after every accolade, to minimize DynamoDB calls and avoid role-thrashing mid-week.

## Stretch goals

- Automated game API integration for accolade categories like "most kills"
- Live/real-time rank role updates instead of weekly finalization
- Point transfers between users (`/points give @user`)
- Per-server (per-guild) leaderboards
- Terraform rebuild of the manually-built infrastructure, to additionally demonstrate Infrastructure as Code and reproducibility

Back to [[Home]]