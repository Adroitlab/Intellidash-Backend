# IntelliDash — Backend

> **The data engine powering real-time contributor intelligence for the Stellar ecosystem.**

---

## Table of Contents

- [Project Overview](#project-overview)
- [Aim](#aim)
- [Objectives](#objectives)
- [Tech Stack](#tech-stack)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Available Scripts](#available-scripts)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

The IntelliDash Backend is a scalable Node.js API server that serves as the central data engine for the IntelliDash platform. It orchestrates GitHub API ingestion, computes repository health scores, manages contributor profiles, handles GitHub OAuth authentication, and exposes a structured GraphQL and REST interface consumed by the frontend.

It also acts as the bridge between the Stellar blockchain layer and the application — reading on-chain credential data issued by IntelliDash Soroban smart contracts and relaying it to the frontend in a consumable format.

---

## Aim

To build a robust, maintainable, and horizontally scalable backend service that reliably aggregates, processes, and serves open-source contribution data across the Stellar ecosystem — forming the authoritative data layer of an industry-standard contributor intelligence platform.

---

## Objectives

- Implement secure GitHub OAuth 2.0 authentication and session management with JWT
- Ingest and normalise repository data from the GitHub REST and GraphQL APIs across multiple Stellar-ecosystem organisations
- Compute and cache repository health scores based on configurable metrics including PR merge rates, issue resolution times, commit frequency, and contributor diversity
- Detect and flag contribution bottlenecks — stale PRs, inactive issues, and unreviewed code — through scheduled background jobs
- Expose a versioned REST API and a GraphQL API for frontend data consumption
- Maintain a contributor profile data model that aggregates cross-repository contribution history
- Interface with Soroban smart contracts to read and write on-chain credential attestations
- Support horizontal scaling through stateless service design and Redis-backed caching
- Provide structured logging, health check endpoints, and observability hooks for production deployment

---

## Tech Stack

### Core Runtime & Framework

| Technology | Version | Purpose |
|---|---|---|
| [Node.js](https://nodejs.org) | 20.x LTS | Runtime environment |
| [TypeScript](https://www.typescriptlang.org) | 5.x | Type safety across the codebase |
| [Express.js](https://expressjs.com) | 4.x | HTTP server and REST routing |
| [Apollo Server](https://www.apollographql.com/docs/apollo-server) | 4.x | GraphQL API layer |

### Database & ORM

| Technology | Version | Purpose |
|---|---|---|
| [PostgreSQL](https://www.postgresql.org) | 16.x | Primary relational data store |
| [Prisma](https://www.prisma.io) | 5.x | Type-safe ORM and migration management |
| [Redis](https://redis.io) | 7.x | Caching, rate limiting, and job queues |

### Background Jobs & Queues

| Technology | Version | Purpose |
|---|---|---|
| [BullMQ](https://bullmq.io) | 5.x | Redis-backed job queue for async data ingestion |
| [node-cron](https://github.com/node-cron/node-cron) | 3.x | Scheduled tasks for periodic health score recomputation |

### GitHub Integration

| Technology | Purpose |
|---|---|
| [Octokit REST](https://github.com/octokit/rest.js) | GitHub REST API v3 client |
| [Octokit GraphQL](https://github.com/octokit/graphql.js) | GitHub GraphQL API v4 client |
| GitHub Webhooks | Real-time event ingestion for PR and issue updates |

### Blockchain Integration

| Technology | Version | Purpose |
|---|---|---|
| [Stellar SDK (JS)](https://stellar.github.io/js-stellar-sdk) | 12.x | Soroban contract calls and Stellar network interaction |
| [Stellar Horizon](https://developers.stellar.org/network/horizon) | — | Historical transaction and account queries |

### Authentication & Security

| Technology | Purpose |
|---|---|
| GitHub OAuth 2.0 | User authentication |
| [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) | JWT generation and verification |
| [helmet](https://helmetjs.github.io) | HTTP security headers |
| [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit) | API rate limiting |
| [zod](https://zod.dev) | Request schema validation |

### Testing

| Technology | Version | Purpose |
|---|---|---|
| [Jest](https://jestjs.io) | 29.x | Unit and integration testing |
| [Supertest](https://github.com/ladjs/supertest) | 6.x | HTTP endpoint integration tests |
| [testcontainers](https://testcontainers.com/guides/nodejs-integration-testing) | 10.x | Ephemeral PostgreSQL and Redis for tests |

### Observability & Tooling

| Technology | Purpose |
|---|---|
| [Pino](https://getpino.io) | Structured JSON logging |
| [OpenTelemetry](https://opentelemetry.io) | Distributed tracing and metrics |
| [Prometheus client](https://github.com/siimon/prom-client) | Metrics exposure for Prometheus scraping |
| ESLint + Prettier | Code linting and formatting |
| Husky + lint-staged | Pre-commit hooks |
| GitHub Actions | CI/CD pipeline |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    IntelliDash Backend                  │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  REST API    │    │  GraphQL API │                  │
│  │  (Express)   │    │  (Apollo)    │                  │
│  └──────┬───────┘    └──────┬───────┘                  │
│         │                   │                           │
│         └─────────┬─────────┘                           │
│                   │                                     │
│         ┌─────────▼─────────┐                           │
│         │   Service Layer   │                           │
│         │  (Business Logic) │                           │
│         └────────┬──────────┘                           │
│                  │                                      │
│    ┌─────────────┼──────────────┐                       │
│    │             │              │                       │
│  ┌─▼──────┐  ┌──▼──────┐  ┌───▼──────┐                │
│  │Postgres│  │  Redis  │  │ BullMQ   │                │
│  │(Prisma)│  │ (Cache) │  │ (Queues) │                │
│  └────────┘  └─────────┘  └──────────┘                │
│                                                         │
│  ┌──────────────────────────────┐                       │
│  │       External Services      │                       │
│  │  GitHub API │ Stellar/Soroban│                       │
│  └──────────────────────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
intellidash-backend/
├── prisma/
│   ├── schema.prisma           # Database schema
│   └── migrations/             # Prisma migration history
├── src/
│   ├── api/
│   │   ├── rest/
│   │   │   ├── routes/         # Express route handlers
│   │   │   └── middleware/     # Auth, rate limiting, validation
│   │   └── graphql/
│   │       ├── schema/         # GraphQL type definitions
│   │       └── resolvers/      # GraphQL resolvers
│   ├── services/
│   │   ├── github/             # GitHub API ingestion logic
│   │   ├── health/             # Repository health score computation
│   │   ├── contributors/       # Contributor profile management
│   │   ├── auth/               # OAuth and JWT logic
│   │   └── stellar/            # Stellar SDK and Soroban integration
│   ├── jobs/
│   │   ├── workers/            # BullMQ worker definitions
│   │   └── schedulers/         # node-cron scheduled jobs
│   ├── lib/
│   │   ├── prisma.ts           # Prisma client singleton
│   │   ├── redis.ts            # Redis client singleton
│   │   └── logger.ts           # Pino logger setup
│   ├── types/                  # Global TypeScript types and interfaces
│   ├── config/                 # Environment config and constants
│   └── server.ts               # Express + Apollo app entry point
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── .env.example
├── .eslintrc.cjs
├── jest.config.ts
├── tsconfig.json
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js >= 20.x
- npm >= 10.x or pnpm >= 9.x
- PostgreSQL 16.x instance
- Redis 7.x instance
- GitHub OAuth App credentials
- Docker (optional, for local Postgres and Redis via `docker-compose`)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/intellidash-backend.git
cd intellidash-backend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Start supporting services (optional, requires Docker)
docker-compose up -d postgres redis

# Run database migrations
npx prisma migrate dev

# Start the development server
npm run dev
```

The API will be available at `http://localhost:4000`.  
GraphQL Playground: `http://localhost:4000/graphql`

---

## Environment Variables

```env
# Application
NODE_ENV=development
PORT=4000
APP_URL=http://localhost:4000

# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/intellidash

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your_jwt_secret_minimum_32_characters
JWT_EXPIRES_IN=7d

# GitHub OAuth
GITHUB_CLIENT_ID=your_github_oauth_client_id
GITHUB_CLIENT_SECRET=your_github_oauth_client_secret
GITHUB_CALLBACK_URL=http://localhost:4000/api/v1/auth/github/callback
GITHUB_PERSONAL_ACCESS_TOKEN=your_pat_for_api_ingestion

# Stellar
STELLAR_NETWORK=testnet                                # testnet | mainnet
STELLAR_RPC_URL=https://soroban-testnet.stellar.org
STELLAR_HORIZON_URL=https://horizon-testnet.stellar.org
INTELLIDASH_CONTRACT_ID=your_deployed_soroban_contract_id

# Frontend
FRONTEND_URL=http://localhost:5173
```

---

## API Reference

### REST Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Service health check |
| `GET` | `/api/v1/auth/github` | Initiate GitHub OAuth flow |
| `GET` | `/api/v1/auth/github/callback` | GitHub OAuth callback |
| `GET` | `/api/v1/contributors/:username` | Get contributor profile |
| `GET` | `/api/v1/repositories` | List tracked repositories |
| `GET` | `/api/v1/repositories/:owner/:repo/health` | Get repository health score |
| `GET` | `/api/v1/repositories/:owner/:repo/bottlenecks` | Get detected bottlenecks |
| `GET` | `/api/v1/leaderboard` | Global contributor leaderboard |

### GraphQL

The GraphQL schema and introspection are available at `/graphql` in development. Key query types include `Contributor`, `Repository`, `HealthScore`, `Bottleneck`, and `Activity`.

---

## Available Scripts

```bash
npm run dev              # Start dev server with ts-node and watch mode
npm run build            # Compile TypeScript to dist/
npm run start            # Run compiled production build
npm run test             # Run Jest test suite
npm run test:watch       # Run Jest in watch mode
npm run test:coverage    # Generate coverage report
npm run lint             # Run ESLint
npm run format           # Run Prettier
npm run type-check       # TypeScript compiler check (no emit)
npm run db:migrate       # Run Prisma migrations
npm run db:studio        # Open Prisma Studio
npm run db:seed          # Seed database with development fixtures
```

---

## Contributing

Contributions are welcome. Please read the root-level [CONTRIBUTING.md](../CONTRIBUTING.md). All PRs require passing CI and at least one reviewer approval. Branch naming convention: `feat/`, `fix/`, `chore/`, `docs/`.

---

## License

[Apache 2.0](../LICENSE)
