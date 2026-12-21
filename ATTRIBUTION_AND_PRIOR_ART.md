# Attribution and Prior Art

`leadova` is an original TypeScript and SvelteKit full-stack workspace built on open-source web, database, and caching packages (installed via `npm` workspaces; no third-party source code is vendored):

1. **Backend & Storage Runtime**: Node.js (`>=22`), Express 5, TypeScript, Zod schema validation, Knex.js SQL migrations on PostgreSQL, `ioredis`, Pino structured logging, and Helmet CSP security headers.
2. **Frontend & Edge Stack**: SvelteKit with dynamic `[country]/[vertical]` routing, Vite, and Caddy reverse proxy via Docker Compose.
3. **Consent-Aware Entity Intake & Probabilistic Deduplication**: Informed by explicit opt-in consent ledgering and continuous entity-record completeness scoring across multi-source batch imports.

## Related Open-Core & Hosted Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (MIT): Multi-Silo Org Brain generator with continuous `0-100%` analog confidence calibration (`70%` Default Usable Confidence), SCD2 snapshot deltas, and MCP server.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader) and [Vault Plans](https://teleionlabs.com/pricing): Continuous `0-100%` confidence/contention grading and Free Sandbox + Pro/Team/Agency Multi-Silo Org Brain vaults.
