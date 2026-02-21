# CLAUDE.md — Alpha_Gradient Trading Platform

This file provides context and conventions for AI assistants (Claude and others) working on this codebase.

## Project Overview

**Alpha_Gradient** is a trading platform project. As of the initial commit, the repository contains only foundational scaffolding — no source code, configuration files, or infrastructure has been added yet. This document captures the intended conventions and workflows to follow as the project grows.

- **Owner:** jhamerman1-eng
- **Stage:** Pre-development (repository initialized, no implementation yet)
- **Domain:** Financial trading / algorithmic trading platform

---

## Current Repository State

```
Alpha_Gradient-/
├── .git/
├── CLAUDE.md       ← this file
└── README.md       ← project title only
```

There are currently no source files, package configs, tests, or CI pipelines. All development is greenfield.

---

## Development Branch Conventions

- The `master` branch is the stable/main branch.
- Feature and AI-generated work branches follow the pattern: `claude/<descriptor>-<session-id>`
- Always develop on a named branch and open a PR before merging to `master`.

---

## What to Do Before Writing Code

Since this project has no stack decisions made yet, when starting implementation:

1. **Confirm the tech stack** — Ask the project owner which languages, frameworks, and data sources to use before generating code.
2. **Check for new files** — Run `ls -la` and `git status` to verify the current repo state. This file may be out of date.
3. **Read any new configs** — If `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, or equivalent files exist, read them before writing code.
4. **Do not assume a framework** — The trading platform may use Python (FastAPI, Flask, Django), Node.js (Express, Fastify), Go, Rust, or a combination.

---

## General Code Conventions (to apply once a stack is chosen)

### All Languages
- Prefer explicit over implicit: name variables clearly, avoid abbreviations.
- Financial precision: **never use floating-point arithmetic for monetary values or quantities**. Use `Decimal` (Python), `BigDecimal` (Java/JVM), or integer-based fixed-point arithmetic. Floating-point rounding errors in trading logic cause real monetary loss.
- Keep business logic separate from I/O and framework code.
- No secrets or API keys in source files — use environment variables or a secrets manager.

### If Python is used
- Target Python 3.11+.
- Use type annotations (`mypy` or `pyright` compatible).
- Use `black` for formatting, `ruff` for linting.
- Prefer `pytest` for testing.
- Use `decimal.Decimal` for all price and quantity arithmetic.

### If TypeScript/Node.js is used
- Target TypeScript 5+, strict mode enabled.
- Use ESLint + Prettier for linting/formatting.
- Prefer `vitest` or `jest` for testing.
- Use `BigInt` or a dedicated fixed-point library for financial math (never `number` for prices).

### If Go is used
- Follow standard Go formatting (`gofmt`/`goimports`).
- Use `testify` or stdlib `testing` for tests.
- Use `shopspring/decimal` or `cockroachdb/apd` for financial arithmetic.

---

## Domain Conventions

These apply regardless of tech stack:

- **Price** — always store and transmit as a string or integer (e.g., price in basis points or smallest denomination) to avoid float precision issues.
- **Order states** — use an explicit state machine: `pending → open → partially_filled → filled | cancelled | rejected`.
- **Timestamps** — always store in UTC; use ISO 8601 strings or Unix epoch milliseconds.
- **Symbols / Tickers** — normalize to uppercase, e.g., `BTC/USDT`, `AAPL`.
- **Logging** — log all order lifecycle events with a correlation/order ID for auditability.

---

## Testing Expectations

When tests exist, always run them before committing. The command will depend on the stack:

| Stack | Expected command |
|-------|-----------------|
| Python | `pytest` |
| Node.js / TS | `npm test` or `pnpm test` |
| Go | `go test ./...` |
| Rust | `cargo test` |

Do not commit code that breaks existing tests.

---

## Git Workflow

1. Create a branch from `master`: `git checkout -b feature/<short-description>`
2. Make focused, atomic commits — one logical change per commit.
3. Commit message format: `<type>: <short description>` (e.g., `feat: add order book data model`, `fix: correct decimal precision in fill calculation`).
4. Push with: `git push -u origin <branch-name>`
5. Open a pull request targeting `master`.

---

## Security Considerations (Trading Domain)

- **Authentication:** all API endpoints must be authenticated. Never expose raw trading endpoints without auth.
- **Authorization:** enforce that users can only interact with their own orders/positions.
- **Rate limiting:** protect order entry endpoints from abuse.
- **Input validation:** validate all order parameters (side, quantity > 0, price > 0, valid symbol) at the API boundary.
- **Audit trail:** do not delete order or trade records. Use soft deletes or append-only logs.

---

## Things to Avoid

- Do not add floating-point math for prices or quantities — this is a hard rule for any trading system.
- Do not hard-code exchange API keys, broker credentials, or database URLs in source files.
- Do not silently swallow exceptions in order execution paths — all errors must be logged and propagated.
- Do not implement speculative features or over-engineer before core functionality exists.

---

## How to Update This File

Update `CLAUDE.md` whenever:
- A tech stack decision is made.
- New tooling (linters, formatters, test runners) is added.
- New domain concepts or data models are introduced.
- Deployment or environment setup steps are defined.

Keep this file accurate — an outdated CLAUDE.md misleads future AI sessions.
