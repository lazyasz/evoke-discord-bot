# Product & Integration Spec: Evoke Discord Bot

## Purpose

Centralize repetitive Evoke Esports community tasks inside Discord—where players already communicate—while keeping the bot decoupled from any specific website implementation.

## Core Workflows

| Workflow | Entry Point | Outcome |
| :--- | :--- | :--- |
| Player registration | `/register` | Collects game profile details, validates inputs, guards against duplicates, assigns game roles |
| Profile lookup | `/profile` | Displays registered player details |
| Tournament updates | `/tournaments` | Lists active/upcoming tournaments via API adapter |
| Player feedback | `/feedback` | Captures structured feedback without manual DM tracking |
| Admin / announcements | `/admin`, `/announce-social` | Restricted operational commands with logging |

## Key Design Decision: Decoupled API Contract

By isolating external calls behind `IEvokeApiClient`, two workstreams can move in parallel:
- **Bot & operations UX** can run end-to-end against `mock-evoke-api.ts`.
- **Website/backend** only needs to satisfy the agreed API contract (`src/services/api/types.ts`).

## Verification & Open Risks

- Includes unit and integration tests under `tests/` (`validation`, `role-service`, `mock-api`, `registration-flow`, `tournament-flow`, `audit`).
- Before live server use: confirm Discord role permissions hierarchy, rate-limit thresholds during registration spikes, and secure secret management for bot tokens.
