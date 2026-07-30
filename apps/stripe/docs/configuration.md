# Configuration

This document is an exhaustive reference of every configuration surface in the Stripe app: environment
variables, per-tenant (dashboard-managed) config, build/deploy config, and operational scripts.

## 1. Environment variables

Validated at startup via [`src/lib/env.ts`](../src/lib/env.ts) using `@t3-oss/env-nextjs` + `zod`. If a
required variable is missing or malformed, the app fails to boot with a validation error. Local values go
in `.env` (copy from [`.env.example`](../.env.example); test-only values go in `.env.test`, see
[`.env.test.example`](../.env.test.example)).

### App identity / runtime

| Variable | Required | Default | Notes |
|---|---|---|---|
| `APP_NAME` | no | `Stripe` | Display name shown in the Saleor dashboard, useful to distinguish environments. |
| `MANIFEST_APP_ID` | no | `saleor.app.payment.stripe` | App identifier reported in the manifest. |
| `APL` | no | `file` | Auth Persistence Layer: `file`, `dynamodb`, or `saleor-cloud`. Production should use `dynamodb`. See [Switching APL](#switching-apl) below. |
| `APP_API_BASE_URL` | no | — | Overrides the base URL Saleor uses to reach the app's API (e.g. for local Docker setups, `http://host.docker.internal:3000`). |
| `APP_IFRAME_BASE_URL` | no | — | Overrides the base URL used for the dashboard iframe (e.g. `http://localhost:3000` when Saleor runs in Docker). |
| `APPSTORE_URL` | no | — | Link-back URL to the app's Saleor App Store listing. |
| `ALLOWED_DOMAIN_PATTERN` | no | — | Regex restricting which Saleor domains may install the app. |
| `PORT` | no | `3000` | HTTP port for `next start`/`next dev`. |
| `ENV` | no | `local` | One of `local`, `development`, `staging`, `production`. Tags observability data (Sentry/OTEL). |
| `NODE_ENV` | no | `development` | Standard Node environment (`development`, `production`, `test`). |
| `APP_LOG_LEVEL` | no | `info` | One of `fatal`, `error`, `warn`, `info`, `debug`, `trace`. |

#### Switching APL

The APL implementation is selected once at boot in [`src/lib/saleor-app.ts`](../src/lib/saleor-app.ts)
based on `env.APL`. `file` (the default) needs no further setup and is meant for local development only —
it is not durable across deploys. To use `dynamodb` in a real environment:

1. Set `APL=dynamodb` plus the [DynamoDB / AWS variables](#dynamodb--aws) below (`DYNAMODB_MAIN_TABLE_NAME`,
   `AWS_REGION`, credentials).
2. Ensure that table exists with a `PK` (string, `HASH`) / `SK` (string, `RANGE`) key schema — the same
   table backs both the APL and the per-tenant Stripe config (see
   [`dynamo-main-table.ts`](../src/modules/dynamodb/dynamo-main-table.ts)). Locally, `pnpm setup-dynamodb`
   creates it against a local DynamoDB container (`AWS_ENDPOINT_URL`, defaults to `http://localhost:8000`);
   in a real AWS account, provision a table with the same key schema yourself (this repo has no IaC for a
   live table).
3. Restart the app — `env.APL` is only read once at module load.

Within that table, APL rows are keyed by `saleorApiUrl` alone, so they survive app reinstalls, while
per-tenant Stripe config rows are keyed by `saleorApiUrl + appId`, so reinstalling the app resets config
but keeps the existing auth token.

### Secrets / encryption

| Variable | Required | Notes |
|---|---|---|
| `SECRET_KEY` | **yes** | AES-256-CBC key, 16 or 32 bytes hex-encoded (`openssl rand -hex 32`). Encrypts sensitive config (e.g. Stripe restricted keys) at rest in DynamoDB. |
| `NEW_SECRET_KEY` | no | Rotation target. See [`secret-key-resolution.ts`](../../../packages/shared/src/secret-key-resolution.ts) and the [key rotation procedure](#key-rotation) below. |

### DynamoDB / AWS

| Variable | Required | Default | Notes |
|---|---|---|---|
| `DYNAMODB_MAIN_TABLE_NAME` | **yes** | — | Single-table name backing app config, transaction records, and (optionally) APL. |
| `DYNAMODB_REQUEST_TIMEOUT_MS` | no | `5000` | Per-request timeout. |
| `DYNAMODB_CONNECTION_TIMEOUT_MS` | no | `2000` | Connection-phase (DNS/TCP/TLS) timeout. |
| `AWS_REGION` | **yes** | — | Region for the DynamoDB client. For non-AWS deployments, any placeholder string works — see [Self-hosting without AWS](#self-hosting-without-aws). |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | no | — | Static credentials. Used when `AWS_ROLE_ARN` is not set. |
| `AWS_ROLE_ARN` | no | — | If set, credentials are resolved via Vercel OIDC (`@vercel/oidc-aws-credentials-provider`) instead of static keys — takes priority over `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`. Only applicable when hosted on Vercel and assuming a real AWS IAM role; leave unset otherwise. |
| `AWS_ENDPOINT_URL` | no | — | **Not validated by the app's zod schema** — read natively by the AWS SDK. Overrides where requests are sent. Used to point at local DynamoDB (`http://localhost:8000`) in dev/integration tests, and is the key variable for self-hosting (see below). |

#### Self-hosting without AWS

None of this actually requires an AWS account. The app talks to its database using the **DynamoDB wire
protocol**, and the AWS SDK is just the client library for that protocol — any server that implements the
same API works, including one you run yourself. `AWS_REGION`/`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`
only need to be *present*, not real, for a self-hosted target; `AWS_ENDPOINT_URL` is what actually points
the SDK at your server, and `AWS_ROLE_ARN` should be left unset entirely (it's Vercel→AWS OIDC-specific).

Two realistic self-hosted options:

1. **[`amazon/dynamodb-local`](https://hub.docker.com/r/amazon/dynamodb-local)** — the same image this
   repo already uses for integration tests (see
   [`docker-compose.yml`](../src/__tests__/integration/docker-compose.yml)). Runs as a plain container, no
   AWS account needed. Amazon positions it as a dev/test tool rather than a supported production database
   (no built-in replication/HA), but it's commonly self-hosted for small deployments anyway.
2. **[ScyllaDB Alternator](https://www.scylladb.com/product/alternator/)** — a production-grade,
   self-hostable server implementing the DynamoDB API, if you need real HA/persistence guarantees.

Either way, point the app at it with:

```bash
AWS_REGION=localhost
AWS_ACCESS_KEY_ID=local
AWS_SECRET_ACCESS_KEY=local
AWS_ENDPOINT_URL=http://<your-dynamodb-host>:8000
DYNAMODB_MAIN_TABLE_NAME=stripe-main-table
# AWS_ROLE_ARN left unset
```

then create the table (same `PK`/`SK` schema as [Switching APL](#switching-apl) describes) against that
endpoint:

```bash
pnpm setup-dynamodb --endpoint-url=http://<your-dynamodb-host>:8000
```

#### Production Docker image

[`Dockerfile`](../Dockerfile) is a multi-stage production build — not the same thing as
[`.devcontainer/stripe`](../../../.devcontainer/stripe), which is dev-only (mounts source as a volume,
never actually builds/serves the app). Build it from the **monorepo root**, since the build context needs
to reach `packages/*`:

```bash
docker build -f apps/stripe/Dockerfile -t saleor-app-stripe .
```

It uses Next.js `output: "standalone"` ([`next.config.ts`](../next.config.ts)) so the final image only
ships the `node_modules` files actually needed at runtime, not the whole workspace.

**Build-time placeholders vs. runtime env vars.** The build stage sets throwaway values for `SECRET_KEY`,
`DYNAMODB_MAIN_TABLE_NAME`, and `AWS_REGION` (as Dockerfile `ARG`s). This isn't because the build needs a
real database connection — it's because Next's "collecting page data" build step loads every route module
to inspect its exports, which runs `src/lib/env.ts`'s top-level validation even though nothing is served
yet. The compiled `server.js` re-reads real `process.env` as a fresh process when the container actually
starts, so these placeholders never take effect — supply the real values via `docker run -e` /
`environment:` in compose, same as any other deployment.

The one exception is `NEXT_PUBLIC_SENTRY_DSN`: being a `NEXT_PUBLIC_` variable, Next inlines it into the
client JS bundle **at build time**. If you want client-side Sentry, pass it as a `--build-arg`, not a
runtime env var — setting it at `docker run` time has no effect on an already-built image.

See [`docker-compose.prod.yml`](../docker-compose.prod.yml) for a runnable example wiring the image up to
a self-hosted DynamoDB per [Self-hosting without AWS](#self-hosting-without-aws) above, including a one-off
init step that creates the table via the AWS CLI (the production image itself has no `pnpm`/dev tooling,
so `pnpm setup-dynamodb` isn't available inside it — only from a source checkout).

### Observability

| Variable | Required | Default | Notes |
|---|---|---|---|
| `OTEL_ENABLED` | no | `false` | Enables OpenTelemetry instrumentation (see [`instrumentations/otel-node.ts`](../src/instrumentations/otel-node.ts)). |
| `OTEL_SERVICE_NAME` | no | `saleor-app-payment-stripe` | Service name reported to the OTEL collector. |
| `OTEL_ACCESS_TOKEN` | no | — | Auth token for the span processor/exporter. |
| `NEXT_PUBLIC_SENTRY_DSN` | no | — | Client-exposed (prefixed `NEXT_PUBLIC_`) Sentry DSN, used both client- and server-side. |

The following are **not** part of the app's zod schema but are read directly by build tooling / the OTEL
SDK / CI (declared as `globalEnv` in the root [`turbo.json`](../../../turbo.json)):
`SENTRY_ORG`, `SENTRY_PROJECT` (Sentry build plugin in [`next.config.ts`](../next.config.ts)),
`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_LOG_LEVEL`, `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG`.

### Vercel / deployment metadata

| Variable | Required | Notes |
|---|---|---|
| `VERCEL_ENV` | no | Auto-populated by Vercel; forwarded as an OTEL attribute. |
| `VERCEL_GIT_COMMIT_SHA` | no | Auto-populated by Vercel; forwarded as the OTEL commit-sha attribute. |
| `REPOSITORY_URL` | no | Forwarded as an OTEL attribute for linking traces back to source. |
| `STRIPE_PARTNER_ID` | no | Stripe Partner/OAuth client id, if the app authenticates via Stripe Connect partner flow. |

### Key rotation

When rotating `SECRET_KEY`:
1. Set `NEW_SECRET_KEY` — the app now **encrypts new writes** with it, but still decrypts old data with `SECRET_KEY` as a fallback.
2. Run `pnpm rotate-secret-key` (or `pnpm rotate-secret-key:dry-run` first) to re-encrypt existing DynamoDB rows.
3. Once complete: delete `SECRET_KEY`, set it to the value that was in `NEW_SECRET_KEY`, and remove `NEW_SECRET_KEY`.

## 2. Per-tenant configuration (dashboard-managed, stored in DynamoDB)

Unlike the env vars above (deployment-wide), Stripe credentials are configured **per Saleor instance** via
the app's dashboard UI, stored encrypted in the DynamoDB table named by `DYNAMODB_MAIN_TABLE_NAME`. See
[`src/modules/app-config`](../src/modules/app-config).

Each named config (`StripeConfig`, [domain model](../src/modules/app-config/domain/stripe-config.ts)) holds:

| Field | Notes |
|---|---|
| `name` | Human-readable label shown in the dashboard. |
| `id` | Generated identifier. |
| `publishableKey` | Stripe publishable key (`pk_test_...` / `pk_live_...`), sent to the client. |
| `restrictedKey` | Stripe restricted key (`rk_test_...` / `rk_live_...`), encrypted at rest, masked in the UI (`...last4`). |
| `webhookSecret` | Secret used to verify inbound Stripe webhook signatures. |
| `webhookId` | Id of the Stripe-side webhook endpoint the app registered. |

Validation enforces that `publishableKey` and `restrictedKey` belong to the same Stripe environment (both
`test` or both `live`).

Configs are then mapped to Saleor **channels** (`AppRootConfig.chanelConfigMapping`, one config per
channel) so different channels can charge through different Stripe accounts. Managed through tRPC
handlers in [`src/modules/app-config/trpc-handlers`](../src/modules/app-config/trpc-handlers):
`new-stripe-config`, `get-stripe-configs-list`, `remove-stripe-config`, `update-mapping`,
`get-stripe-configs-channels-mapping`, `get-saleor-channels`.

## 3. App manifest & permissions

Declared in [`src/app/api/manifest/route.ts`](../src/app/api/manifest/route.ts) and
[`src/lib/required-client-permissions.ts`](../src/lib/required-client-permissions.ts):

- Required Saleor permissions: the shared baseline (`REQUIRED_SALEOR_PERMISSIONS`) plus `HANDLE_PAYMENTS`.
- Required Saleor version: `>=3.21 <4`.
- Registers 6 webhooks (payment gateway initialize + transaction initialize/process/charge/cancel/refund),
  built from the `webhook-definition.ts` file next to each webhook's `route.ts`.

## 4. Build & deploy configuration

- **[`next.config.ts`](../next.config.ts)** — transpiles shared workspace packages, marks AWS SDK/DynamoDB
  packages as server-external (not bundled), wraps the config with `withSentryConfig` (must stay the
  outermost wrapper).
- **[`vercel.json`](../vercel.json)** — deploys to `dub1` and `iad1` regions.
- **[`turbo.json`](../../../turbo.json)** (root) — declares which env vars are allowed to affect the Turbo
  build cache (`globalEnv`).
- **`package.json` → `config.saleor.schemaVersion`** — pins the Saleor GraphQL schema version used by
  `pnpm generate:app-webhooks-types`.
- **Root `.npmrc` / `pnpm-workspace.yaml` `catalog`** — pins every shared dependency version across the
  monorepo; app `package.json` files reference `catalog:` instead of hardcoded versions.

## 5. Operational scripts

All in [`scripts/`](../scripts), run via `pnpm <script>` from `apps/stripe`:

| Script | Purpose | Flags |
|---|---|---|
| `deploy` | Deploys the app. | — |
| `migrate` | Runs webhook migration ([`run-webhooks-migration.ts`](../scripts/run-webhooks-migration.ts)). | `--dry-run` |
| `rotate-secret-key` | Re-encrypts DynamoDB rows from `SECRET_KEY` to `NEW_SECRET_KEY` (see [key rotation](#key-rotation)). | `--dry-run` |
| `setup-dynamodb` | Creates the local DynamoDB table for development. | see `--help` in the script |
| `generate:app-webhooks-types` | Generates TypeScript types for Saleor webhook payloads. | `--json-schema-version` (sourced from `package.json` config) |

## 6. Env file reference

| File | Purpose |
|---|---|
| `.env.example` | Template for local development — copy to `.env`. |
| `.env.test.example` | Template for integration/e2e tests — copy to `.env.test`. Adds `INTEGRATION_*` (Stripe test keys, Saleor API URL) and `E2E_*` (Playwright target URL, channel slugs) variables consumed only by tests, not by `src/lib/env.ts`. |
| `.env` / `.env.test` | Actual local values — gitignored, never commit. |
