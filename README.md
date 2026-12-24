# Evoke Discord Bot

TypeScript Discord bot prototype designed for **Evoke Esports** community operations—covering player registration (BGMI, Valorant, EA FC), role assignment, duplicate-account checks, feedback intake, tournament listings, and admin commands.

> **Scope & attribution note:** Architectural prototype using an adapter interface (`IEvokeApiClient`) with a mock API implementation for safe testing without a live backend. Implementation includes assisted prototyping.

## Key Artifacts

- [Product & Integration Spec](docs/product-spec.md) — Community workflows, role boundaries, adapter contract rationale, and test strategy.

## Why the Adapter Layer Matters

All Discord commands and domain services talk to a single interface (`src/services/api/evoke-api.interface.ts`) instead of calling a specific website database directly. That separation lets community workflows be specified, tested (via `mock-evoke-api.ts`), and reviewed independently of whichever backend powers the website later.

## Repository Structure

```text
evoke-discord-bot/
├── docs/              Product and integration specification
├── src/
│   ├── commands/      Slash commands (register, profile, tournaments, feedback, admin)
│   ├── config/        Environment parsing, constants, supported games
│   ├── events/        Discord ready and interaction listeners
│   ├── interactions/  Button/modal handlers
│   ├── services/      Domain logic and API adapter layer
│   └── utils/         Validation, sanitization, rate limiting, embeds
├── tests/             Unit and integration tests
├── .env.example       Required configuration template
└── tsconfig.json      TypeScript config
```

## Local Setup (Reference)

Copy `.env.example` to `.env` with your own bot credentials before running against Discord. Never commit `.env`.

```bash
npm install
npm test
npm run build
```
