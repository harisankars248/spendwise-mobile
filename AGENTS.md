# AGENTS.md - spendwise-mobile

Rules are kept once, in the workspace repository: `AGENTS.md` (process, money, AI and privacy)
and `mobile/AGENTS.md` (app conventions). Read both before changing code. Folder
responsibilities: [ARCHITECTURE.md](ARCHITECTURE.md).

- Do not commit or push unless asked. Never commit to `main`.
- No new dependency or external service without approval.
- No financial arithmetic in the app; amounts are strings.
- Never edit generated API types (`core/api/generated/`); keep domain models separate from them (ADR 0016).
