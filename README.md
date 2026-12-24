# Leadova

Full-stack TypeScript and SvelteKit multi-country, multi-vertical B2B lead routing, consent-aware intake, batch import, qualification chatbot, and agent territory management platform.

## Architecture

- **Backend (`backend/`)**: Node.js (`>=22`) + Express 5 + TypeScript API (`/health`, `/ready`, `/api/v1/*`), PostgreSQL via Knex migrations/seeds, Redis (`ioredis`), Zod input validation, JWT + cookie authentication, Pino structured logging, and batch CSV/JSON lead import handlers.
- **Frontend (`frontend/`)**: SvelteKit + Vite web application covering `/dashboard`, `/dashboard/import`, `/[country]`, `/[country]/[vertical]`, `/verticals`, `/businesses`, `/agents`, `/agent`, `/chatbot`, `/consent`, `/partners`, `/developers`, `/pricing`, `/blog`, and `/admin`.
- **Container Stack**: `docker-compose.yml` + `Caddyfile` orchestrating 5 services: `caddy`, `backend`, `frontend`, `postgres`, and `redis`.

## Quickstart

```bash
cp .env.example .env

# Launch 5-service local stack via Docker Compose
make dev
make migrate
make seed
```

Workspace build, lint, and test commands:

```bash
npm run build
npm run lint
make test
```

Health & readiness checks:

```bash
curl -s http://localhost/health
curl -s http://localhost/ready
```

## Core Backend Modules (`backend/src/routes/v1`)

| Module | Responsibility |
| --- | --- |
| `auth.ts`, `admin.ts` | Workspace authentication, session cookies, and operator administration |
| `countries.ts`, `verticals.ts` | Geographic region and industry vertical routing directories |
| `leads.ts`, `import.ts` | Lead capture, qualification scoring, deduplication, and batch import |
| `agents.ts`, `subscribers.ts` | Territory assignment, partner distribution, and consent/subscription tracking |
| `chatbot.ts`, `checkout.ts`, `waitlist.ts`, `blog.ts` | Interactive intake assistant, checkout flows, waitlist, and editorial content |

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- **Continuous `0-100%` Analog Confidence Calibration (`70%` Default Usable Confidence)**: Imported B2B records, chatbot intake answers, and territory matches carry varying completeness, freshness, and cross-source agreement. Calibrate entity resolution and lead qualification onto a continuous `0-100%` (`0-100`) Analog Confidence and Epistemic Contention scale centered on **`70%` (`70/100`) Default Usable Confidence** - retaining partial or cross-source contested records in the analog manifold with their exact `0-100` score rather than discarding leads via hard binary cutoffs.
- **[org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator)** (MIT): Pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`) with continuous `0-100` Analog Confidence, Signal Strength, and Epistemic Contention calibration, SCD2 bi-temporal deltas, and zero-dependency STDIO + Streamable HTTP `/mcp/v1` MCP server.
- **[GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/)**: Interactive browser playground exploring multi-silo `0-100` analog confidence and contention across open-source repositories.
- **[GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain)**: Reference walkthrough fusing CodeGraph, DocGraph, and multi-region entity silos in an analog `0-100` Org Brain.
- **[0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader)**: Live grader scoring entity records, qualification criteria, and cross-silo epistemic contention on a continuous `0-100%` scale (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.
- Agent integration & references: [SKILL.md](SKILL.md), [llms.txt](llms.txt), and [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md).
