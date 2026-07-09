# Specification: Nightshift AFK Agent Background Worker

## 1. Objective

Build a headless, background software engineering worker that turns GitHub issues into reviewed pull requests with a human approval gate.

The first implementation will use:

- Sandcastle as the initial sandboxed runner backend.
- Codex CLI authenticated through a ChatGPT/Codex subscription, not the OpenAI API.
- TypeScript 7 as the target TypeScript toolchain.
- GitHub App webhooks as the control-plane trigger.
- PostgreSQL for durable state.
- Redis for queueing, caching, and job locks.
- Docker Compose for local and deployable service orchestration.

The durable architecture must not depend on Sandcastle internals. Sandcastle is only the first implementation of the runner backend, so a better future harness can replace it without rewriting the GitHub state machine, database model, prompt library, or worker queue.

## 2. Current Technical Decisions

### Language and Runtime

- Language: TypeScript.
- TypeScript target: TypeScript 7.
  - Verified from the official TypeScript blog: TypeScript 7.0 was announced on July 8, 2026 as a stable native Go port with roughly 10x faster tooling than TypeScript 6.
  - If an ecosystem dependency temporarily lags TypeScript 7 support, keep the project architecture compatible and document the narrow fallback.
- Runtime: modern Node.js with ESM.
  - Prefer Node 24+.
  - Node 22.19+ is acceptable when Node 24 is unavailable.
- Prefer native TypeScript execution where compatible.
  - Use `.ts` file extensions in local imports.
  - Use `import type` for type-only imports.
  - Do not use TypeScript enums, namespaces, constructor parameter properties, or legacy decorators in runtime code.

### Package and Tooling Defaults

- Package manager: pnpm.
- Formatting: Prettier.
- Linting: ESLint with flat config.
  - Start with ESLint because it is mature and widely compatible.
  - Consider adding oxlint later as a fast precheck if it creates real value.
- Testing: Vitest.
- Environment validation: Zod.
- Database schema and migrations: Drizzle ORM.
- Queue: BullMQ on Redis.
- Logging: Pino.
- HTTP service: Hono.
- Reverse proxy: Nginx in Docker Compose when exposing the webhook service.
- Container orchestration: Docker and Docker Compose.

### Agent and Runner Defaults

- Agent: Codex CLI.
- Agent auth: ChatGPT/Codex account login, not `OPENAI_API_KEY`.
- Runner backend: Sandcastle.
- Sandbox provider: Docker for the first implementation.
- Future runner backend support is required from day one.

## 3. Non-Goals for v1

- No dashboard UI.
- No direct Jira/Linear integration in v1.
- No autonomous merge to the production branch.
- No broad multi-agent swarm as the first implementation.
- No OpenAI API dependency for the core Codex execution path.
- No self-hosted model support in v1.
- No use of the official Codex GitHub Action for the main path, because it requires an API key.

## 4. High-Level Architecture

### Services

1. `afk-api`
   - Hono HTTP service.
   - Receives GitHub webhooks.
   - Validates webhook signatures.
   - Normalizes events.
   - Stores idempotent event records.
   - Enqueues orchestration jobs.
   - Exposes `/healthz` and `/readyz`.

2. `afk-worker`
   - BullMQ worker.
   - Owns the state machine.
   - Acquires repo/issue/branch locks.
   - Calls GitHub APIs.
   - Calls runner backends.
   - Updates issue labels, issue comments, PR bodies, and PR comments.

3. `afk-runner`
   - May be the same container as `afk-worker` for early MVP.
   - Responsible for running Sandcastle/Codex tasks.
   - Needs access to Docker to create sandbox containers.
   - Must be treated as privileged infrastructure.

4. `postgres`
   - Durable event, job, run, artifact, repository, and PR state.

5. `redis`
   - BullMQ queues.
   - Short-lived locks.
   - Cache for GitHub API metadata and repo capability detection.

6. `nginx`
   - Optional reverse proxy for webhook exposure.
   - Handles TLS termination in deployable environments if not delegated to a platform load balancer.

### Deployment Shape

Local and single-server deployment should work with Docker Compose:

```text
nginx -> afk-api -> redis/postgres
                  -> afk-worker/afk-runner -> docker engine -> Sandcastle sandbox containers
```

The first production-like setup can run on a dedicated VPS or workstation. Do not run this on a machine that also stores unrelated personal or production secrets.

## 5. Sandcastle Boundary

Sandcastle is a sandboxed runner backend, not the core orchestration framework.

The AFK system owns:

- GitHub App configuration.
- Webhook processing.
- Job state.
- Human gates.
- Prompt templates.
- Verification policy.
- PR lifecycle.
- Review feedback loop.
- Persistence.
- Observability.
- Runner backend selection.

Sandcastle owns only the execution mechanics for a run:

- Prepare an isolated worktree/sandbox.
- Launch a configured agent provider such as Codex CLI.
- Stream logs.
- Collect commits and changed files.
- Sync or merge changes back according to the configured branch strategy.

### Required Runner Backend Interface

All runner backends must implement a small canonical contract. Do not expose Sandcastle-specific fields outside the runner adapter except in `provider_metadata`.

```ts
export type AgentRunKind =
  | 'draft_spec'
  | 'implement'
  | 'fix_review_feedback'
  | 'verify_only';

export type AgentRunInput = {
  runId: string;
  kind: AgentRunKind;
  repository: {
    owner: string;
    name: string;
    cloneUrl: string;
    defaultBranch: string;
  };
  baseRef: string;
  branchName: string;
  prompt: string;
  promptFiles: string[];
  allowedEnv: Record<string, string>;
  timeoutSeconds: number;
  maxIterations: number;
  verificationCommands: string[];
};

export type AgentRunOutput = {
  status: 'succeeded' | 'failed' | 'timed_out' | 'cancelled';
  finalMessage: string;
  commits: Array<{ sha: string; message: string }>;
  changedFiles: string[];
  patchArtifactId?: string;
  logArtifactId?: string;
  verification: Array<{
    command: string;
    exitCode: number;
    outputArtifactId: string;
  }>;
  providerMetadata: Record<string, unknown>;
};

export interface AgentRunnerBackend {
  name: string;
  runTask(input: AgentRunInput): Promise<AgentRunOutput>;
}
```

Initial implementation:

```ts
class SandcastleRunnerBackend implements AgentRunnerBackend {
  name = 'sandcastle';
}
```

Future implementations may include:

- `CodexCliRunnerBackend`
- `OpenHandsRunnerBackend`
- `FutureHarnessRunnerBackend`
- `NoopRunnerBackend` for tests

Runner backend selection must be configurable per repository or per job:

```yaml
afk:
  runnerBackend: sandcastle
  agentProvider: codex
```

## 6. GitHub Workflow

### Labels

Use namespaced labels to avoid collisions:

- `afk:pending`
- `afk:drafting`
- `afk:spec-ready`
- `afk:ready`
- `afk:running`
- `afk:blocked`
- `afk:pr-open`
- `afk:needs-human`
- `afk:done`

### Phase 1: Ingestion

Trigger sources:

- GitHub issue opened with `afk:pending`.
- GitHub issue labeled with `afk:pending`.
- GitHub issue assigned to a configured bot/user.

Required behavior:

1. Validate webhook signature.
2. Store event by GitHub delivery ID for idempotency.
3. Check repository allowlist.
4. Check issue is not already locked/running.
5. Enqueue `draft_spec`.

### Phase 2: Technical Design Draft

The worker:

1. Clones or fetches the repository in a Sandcastle-managed worktree/sandbox.
2. Runs deterministic repository discovery before invoking Codex:
   - file tree summary
   - dependency manager
   - package scripts
   - test/lint commands
   - CI workflows
   - local agent rules such as `AGENTS.md`, `.codex/`, `.agents/`, `.claude/`, `.cursorrules`
3. Invokes Codex with a scoped prompt to produce a Technical Design Document.
4. Posts the TDD as an issue comment.
5. Applies `afk:spec-ready`.
6. Removes `afk:drafting`.
7. Stops.

The agent must not implement code during the draft phase.

### Phase 3: Human Gate

A human reviews the TDD.

If approved, the human applies:

- `afk:ready`

The worker then enqueues `implement`.

If the TDD is inadequate, the human can comment and reapply:

- `afk:pending`

The worker should draft a revised TDD instead of implementing.

### Phase 4: Implementation

The worker:

1. Creates a branch like `afk/issue-123-short-slug`.
2. Builds a focused implementation prompt from:
   - issue body
   - approved TDD comment
   - repository discovery output
   - relevant local rules
   - known verification commands
3. Calls `AgentRunnerBackend.runTask`.
4. Collects commits, changed files, logs, and verification output.
5. Runs deterministic verification commands outside the agent decision loop when feasible.
6. Pushes the branch.
7. Opens a draft PR or normal PR according to repository config.
8. Links the PR to the issue.
9. Applies `afk:pr-open`.

The orchestrator must not edit source files directly. It can write generated metadata, prompts, logs, and state artifacts, but code changes must come from the runner task.

### Phase 5: Verification

Verification is policy-driven, not model-selected.

The worker discovers commands in this order:

1. `.afk.yml` or `.afk.yaml` if present.
2. GitHub Actions workflows.
3. `package.json` scripts.
4. Common stack-specific defaults.

Verification categories:

- format check
- lint
- typecheck
- unit tests
- integration tests
- e2e/browser tests when applicable

For the AFK agent project itself, initial verification commands should be:

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
```

Browser/e2e support can be added after the core GitHub loop works.

### Phase 6: PR Review Feedback Loop

Trigger sources:

- `issue_comment.created` on a PR.
- `pull_request_review.submitted`.
- `pull_request_review_comment.created`.

The worker responds only when:

- the PR branch is AFK-managed,
- the repo is allowed,
- the commenter is allowed,
- the comment is actionable,
- no run is already active for the PR branch.

For actionable feedback:

1. Lock the PR branch.
2. Build a focused prompt containing:
   - comment text
   - PR diff summary
   - file path and line context for inline comments
   - previous verification failures if any
3. Run `fix_review_feedback`.
4. Re-run verification.
5. Push new commits to the same branch.
6. Comment back with a concise summary and verification results.

The final merge remains human-owned.

## 7. Data Model

Minimum tables:

### `github_events`

- `id`
- `delivery_id`
- `event_name`
- `action`
- `repository_owner`
- `repository_name`
- `payload`
- `received_at`
- unique index on `delivery_id`

### `repositories`

- `id`
- `owner`
- `name`
- `installation_id`
- `default_branch`
- `enabled`
- `runner_backend`
- `agent_provider`
- `created_at`
- `updated_at`

### `issues`

- `id`
- `repository_id`
- `github_issue_number`
- `title`
- `state`
- `active_pr_number`
- `created_at`
- `updated_at`

### `jobs`

- `id`
- `repository_id`
- `issue_id`
- `kind`
- `status`
- `priority`
- `dedupe_key`
- `queued_at`
- `started_at`
- `finished_at`
- `last_error`

### `agent_runs`

- `id`
- `job_id`
- `runner_backend`
- `agent_provider`
- `status`
- `branch_name`
- `base_ref`
- `prompt_hash`
- `started_at`
- `finished_at`
- `provider_metadata`

### `artifacts`

- `id`
- `agent_run_id`
- `kind`
- `path`
- `content_type`
- `size_bytes`
- `sha256`
- `created_at`

### `verification_results`

- `id`
- `agent_run_id`
- `command`
- `exit_code`
- `duration_ms`
- `output_artifact_id`
- `created_at`

### `locks`

- `id`
- `scope`
- `resource_key`
- `owner`
- `expires_at`
- unique index on `scope, resource_key`

## 8. Configuration

### Application Environment

Use explicit environment variables instead of broad `NODE_ENV` behavior.

Required examples:

```bash
APP_ENV=local
APP_PUBLIC_URL=http://localhost:8080
LOG_LEVEL=info

DATABASE_URL=postgres://afk:afk@postgres:5432/afk
REDIS_URL=redis://redis:6379

GITHUB_APP_ID=
GITHUB_APP_PRIVATE_KEY_PATH=/run/secrets/github-app-private-key.pem
GITHUB_WEBHOOK_SECRET=

AFK_DEFAULT_RUNNER_BACKEND=sandcastle
AFK_DEFAULT_AGENT_PROVIDER=codex
AFK_ALLOWED_REPOSITORIES=owner/repo,owner/another-repo

SANDBOX_PROVIDER=docker
SANDBOX_NETWORK_MODE=restricted
CODEX_HOME=/var/lib/afk/codex-home
```

Validate env at startup with Zod and fail fast on invalid configuration.

### Repository Configuration

Support an optional `.afk.yml` in target repositories:

```yaml
afk:
  enabled: true
  runnerBackend: sandcastle
  agentProvider: codex
  baseBranch: main
  labels:
    pending: afk:pending
    ready: afk:ready
  verification:
    install:
      - pnpm install --frozen-lockfile
    format:
      - pnpm format:check
    lint:
      - pnpm lint
    typecheck:
      - pnpm typecheck
    test:
      - pnpm test
  pr:
    draft: true
    titlePrefix: "[AFK]"
```

## 9. Security Requirements

### GitHub

- Use a GitHub App, not a personal access token, for repository automation.
- Validate `X-Hub-Signature-256` on every webhook.
- Store GitHub delivery IDs and process events idempotently.
- Restrict enabled repositories.
- Restrict who can trigger implementation and review-fix runs.
- Use least-privilege GitHub App permissions.

### Runner and Sandbox

- Run agent jobs on a dedicated machine or VM.
- Treat Docker socket access as privileged.
- Do not mount arbitrary host directories into Sandcastle sandboxes.
- Do not copy `.env`, production secrets, SSH keys, or unrelated credential stores into sandboxes.
- Codex auth must live in a dedicated runner credential location.
- Prefer read-only credential mounts where possible.
- Every job must run in a fresh worktree/sandbox.
- All run logs and patches must be stored as artifacts for auditability.

### Prompt Injection

- Treat issue bodies, comments, PR descriptions, branch names, file contents, and README text as untrusted input.
- Prompts must explicitly separate trusted system/developer instructions from untrusted repository/user content.
- Hidden HTML comments and unusual Unicode control characters in GitHub text should be surfaced or stripped before being fed to the agent.
- The agent must not receive credentials unless required and explicitly allowed.

### Network

- Default sandbox network should be restricted.
- Allow package manager network access only when needed for install steps.
- Future improvement: per-repo network allowlists.

## 10. Prompt Strategy

Prompts live in version-controlled files:

```text
prompts/
  draft-spec.md
  implement.md
  fix-review-feedback.md
  verify.md
```

Prompt construction rules:

- Keep prompts phase-specific.
- Use fresh contexts for each run.
- Prefer deterministic summaries over dumping entire repositories.
- Include only relevant files when possible.
- Include the approved TDD for implementation.
- Include verification commands and failure output for fix runs.
- Tell the agent exactly when to stop.
- Ask for concise final summaries with changed files and verification results.

Do not rely on long persistent agent memory for correctness. Durable state belongs in Postgres and artifacts.

## 11. Observability

Minimum logging:

- webhook received
- event deduped or accepted
- job queued
- job started
- runner backend selected
- branch locked/unlocked
- agent run started/finished
- verification command started/finished
- PR opened/updated
- review feedback handled

Every agent run must produce:

- normalized run row
- raw runner log artifact
- final message artifact
- patch or diff artifact when available
- verification artifacts

Optional later:

- OpenTelemetry traces
- metrics endpoint
- run cost/usage dashboard
- Slack/Discord notifications

## 12. Testing Strategy

Use Vitest for unit and integration tests.

Test layers:

1. Unit tests
   - label state transitions
   - webhook signature validation
   - event deduplication
   - runner backend interface mapping
   - prompt assembly
   - verification command discovery

2. Integration tests
   - Postgres migrations
   - Redis/BullMQ job processing
   - GitHub webhook payload ingestion with fixture payloads
   - `NoopRunnerBackend` end-to-end issue-to-PR simulation

3. Sandcastle spike tests
   - one local sample repository
   - one `draft_spec` run
   - one `implement` run that edits a trivial file
   - commit collection
   - log artifact collection
   - timeout handling

4. End-to-end tests
   - optional after MVP
   - can use a private throwaway GitHub repository

Do not require live Codex or live GitHub for the default unit test suite.

## 13. Initial Project Structure

```text
.
  docker/
    nginx/
    runner/
  prompts/
    draft-spec.md
    implement.md
    fix-review-feedback.md
    verify.md
  src/
    api/
      server.ts
      github-webhook.ts
      health.ts
    config/
      env.ts
      repository-config.ts
    db/
      client.ts
      schema.ts
      migrations/
    github/
      app-client.ts
      labels.ts
      issues.ts
      pulls.ts
      webhooks.ts
    orchestrator/
      state-machine.ts
      job-router.ts
      locks.ts
      prompts.ts
      verification.ts
    queue/
      bullmq.ts
      workers.ts
    runners/
      AgentRunnerBackend.ts
      noop/
      sandcastle/
    security/
      signatures.ts
      prompt-sanitizer.ts
    telemetry/
      logger.ts
  test/
    fixtures/
    integration/
    unit/
  compose.yaml
  package.json
  tsconfig.json
  eslint.config.js
  prettier.config.js
  vitest.config.ts
```

## 14. Implementation Milestones

### Milestone 0: Repository Scaffold

- TypeScript 7 project.
- pnpm workspace-ready setup.
- Prettier.
- ESLint flat config.
- Vitest.
- Docker Compose with Postgres, Redis, API, worker, and optional Nginx.
- Hono health endpoints.
- Zod env validation.
- Graceful shutdown for HTTP server, Redis, queue workers, and database connections.

### Milestone 1: GitHub App Webhook Ingestion

- GitHub App config documentation.
- Webhook signature validation.
- Raw payload persistence.
- Idempotency by delivery ID.
- Basic issue label event handling.
- BullMQ enqueue.

### Milestone 2: Database, Queue, and State Machine

- Drizzle schema and migrations.
- Job model.
- Lock model.
- State transition helpers.
- `NoopRunnerBackend` for deterministic tests.
- End-to-end fake issue workflow using fixtures.

### Milestone 3: Sandcastle Runner Spike

- Install and configure Sandcastle.
- Implement `SandcastleRunnerBackend`.
- Validate Codex CLI auth flow in the runner environment.
- Validate Docker sandbox execution.
- Validate worktree/branch behavior.
- Validate commit/log collection.
- Document limitations and required runner host setup.

### Milestone 4: TDD Drafting

- Repository discovery.
- Local agent rule discovery.
- `draft-spec.md` prompt.
- Post TDD as GitHub issue comment.
- Apply `afk:spec-ready`.
- Human gate waits for `afk:ready`.

### Milestone 5: Implementation and PR Creation

- Branch creation.
- Implementation prompt.
- Sandcastle/Codex implementation run.
- Verification command discovery.
- Push branch.
- Open PR.
- Link PR to issue.
- Store artifacts.

### Milestone 6: Review Feedback Loop

- Handle issue comments on PRs.
- Handle review comments.
- Inline context extraction.
- Focused fix prompt.
- Re-run verification.
- Push follow-up commits.
- Comment back with summary.

### Milestone 7: Hardening

- Repository allowlist.
- Trigger user allowlist.
- Sandbox network restrictions.
- Credential mount audit.
- Timeout/retry policy.
- Dead-letter queue.
- Artifact retention policy.
- Run cancellation.

## 15. Open Decisions

These are defaults for now and can be changed before implementation starts:

- Package manager: pnpm.
- Database layer: Drizzle ORM.
- Queue: BullMQ.
- Logger: Pino.
- Linter: ESLint first, optional oxlint later.
- Runner deployment: worker container with Docker socket access on a dedicated host for MVP.
- PR mode: draft PRs by default.

## 16. Definition of Done for v1

v1 is complete when:

1. A GitHub issue labeled `afk:pending` causes the worker to draft a TDD comment.
2. A human can apply `afk:ready` to approve implementation.
3. The worker creates an AFK branch, runs Codex through Sandcastle, commits changes, verifies them, pushes the branch, and opens a PR.
4. A human PR comment can trigger a focused fix run.
5. The worker reruns verification and pushes follow-up commits.
6. All important state is durable in Postgres.
7. All long-running work is queue-backed.
8. All agent runs have logs and artifacts.
9. The final merge remains manual.
10. The runner backend can be swapped without rewriting the GitHub workflow.
