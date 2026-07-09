# Nightshift

Nightshift is a headless software engineering worker for the work you would otherwise leave until later.

It watches GitHub issues, drafts an implementation plan, waits for a human approval label, runs a coding agent in an isolated sandbox, verifies the result, and opens a pull request. It keeps going on PR feedback, but it does not merge. The human still owns judgment.

## Philosophy

Nightshift is not trying to be a magical engineering department in a trench coat. It is a small control plane around already-useful coding agents.

The project is built around a few blunt rules:

- **State belongs in boring systems.** GitHub, Postgres, Redis, logs, and artifacts are the durable memory. Agent context is disposable.
- **Agents do judgment, code, and repair.** Deterministic software handles webhooks, labels, locks, retries, verification commands, and PR state.
- **Human gates stay explicit.** The worker can draft, implement, verify, and respond to feedback. A person approves the plan and merges the PR.
- **The runner is replaceable.** Sandcastle is the first sandboxed runner backend, not the architecture. A better future harness should be swappable behind the same runner interface.
- **Small runs beat heroic sessions.** Each phase gets a focused prompt, a fresh context, and a clear stopping point.
- **Local rules matter.** Repositories can define their own verification commands, agent instructions, and safety limits.

## Initial Stack

- TypeScript 7
- Node.js 24+
- pnpm
- Hono for the webhook/API service
- PostgreSQL for durable state
- Redis and BullMQ for queues and locks
- Sandcastle as the initial sandboxed runner backend
- Codex CLI authenticated through a ChatGPT/Codex subscription
- Prettier, ESLint, and Vitest
- Docker Compose for local and single-server deployment

TypeScript 7.0 is the target compiler. Because TypeScript 7.0 does not ship the
legacy compiler API, the starter dependency plan follows the TypeScript team's
side-by-side guidance: use the native TypeScript 7 package for `tsc`, while
keeping the `typescript` package name aliased to the TypeScript 6 compatibility
package for ecosystem tools that still import the compiler API.

## First Milestones

1. Scaffold the TypeScript project and local Docker Compose services.
2. Implement GitHub App webhook ingestion with signature validation and event idempotency.
3. Add Postgres schema, Redis queueing, locks, and a `NoopRunnerBackend`.
4. Spike the Sandcastle + Codex CLI runner path in a local sample repository.
5. Draft Technical Design Documents from `afk:pending` issues.
6. Implement approved issues after a human applies `afk:ready`.
7. Open PRs and respond to actionable PR review feedback.

See [spec.md](./spec.md) for the full build specification.

## Development

This repository is intentionally minimal at the start. Install dependencies once the first implementation ticket adds them:

```bash
pnpm install
```

Planned commands:

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
```
