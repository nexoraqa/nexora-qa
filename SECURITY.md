# Security Policy — Nexora QA

Nexora QA handles client call evaluations and agent performance data. Treat security as a product feature.

## Rules
- Never commit passwords, API keys, client data, call recordings, or agent personal data to this repository, docs, or chat.
- Use real server-side authentication. Do not rely on browser-only storage for client data.
- Separate each client company into its own workspace; enforce roles (admin, QA, supervisor, agent) on the server/database, not only in the UI.
- Demo workspaces must contain fake agents and fake calls only.
- Provide backup/export of evaluations and reports, and an access log.

## Before a paid pilot
- [ ] Repository private or sensitive material removed
- [ ] Backend database with login and role-based access
- [ ] Company workspace isolation tested
- [ ] Backup and export tested
- [ ] Demo uses fake data only
- [ ] Data retention/deletion agreed with the client

## Reporting
Report security issues privately to the project owner. Do not open a public issue with client data or credentials.
