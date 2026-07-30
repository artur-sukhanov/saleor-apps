# Production image for apps/stripe.
#
# Build from the MONOREPO ROOT (not this directory) so the build context can reach packages/*:
#   docker build -f apps/stripe/Dockerfile -t saleor-app-stripe .
#
# See apps/stripe/docs/configuration.md#production-docker-image for full docs, including which
# env vars are required at `docker run` time.

ARG NODE_VERSION=24-alpine
ARG TURBO_VERSION=2.4.4

# ---- base -------------------------------------------------------------
FROM node:${NODE_VERSION} AS base
# libc6-compat is required for sharp's prebuilt binaries to work on Alpine (musl).
RUN apk add --no-cache libc6-compat
RUN corepack enable
WORKDIR /app

# ---- pruner ---------------------------------------------------------------
# Computes the minimal manifest + source set for just this app's dependency tree
# (only the workspace packages saleor-app-payment-stripe actually depends on),
# so we don't hand-maintain a COPY list as the monorepo's package set changes.
FROM base AS pruner
ARG TURBO_VERSION
COPY . .
RUN pnpm dlx turbo@${TURBO_VERSION} prune saleor-app-payment-stripe --docker

# ---- deps ---------------------------------------------------------------
# `out/json` from the pruner is just manifests (package.json's, pnpm-lock.yaml,
# pnpm-workspace.yaml, .npmrc) — no source — so this (slow) layer is cached
# unless a dependency actually changed, regardless of source edits.
FROM base AS deps
COPY --from=pruner /app/out/json/ .
RUN pnpm install --frozen-lockfile

# ---- builder ------------------------------------------------------------
FROM deps AS builder
COPY --from=pruner /app/out/full/ .

# These are only needed to survive Next.js's build-time "collecting page data" step, which
# loads every route module (executing src/lib/env.ts's top-level validation) even though
# nothing is actually served during a build. The running container re-validates against real
# runtime env vars on startup (a fresh process), so these placeholders never take effect.
# NEXT_PUBLIC_SENTRY_DSN is the one exception: being NEXT_PUBLIC_, it IS inlined into the
# client bundle at build time — pass a real value here if you want client-side Sentry.
ARG SECRET_KEY=docker-build-placeholder
ARG DYNAMODB_MAIN_TABLE_NAME=docker-build-placeholder
ARG AWS_REGION=docker-build-placeholder
ARG NEXT_PUBLIC_SENTRY_DSN=
ENV SECRET_KEY=${SECRET_KEY} \
    DYNAMODB_MAIN_TABLE_NAME=${DYNAMODB_MAIN_TABLE_NAME} \
    AWS_REGION=${AWS_REGION} \
    NEXT_PUBLIC_SENTRY_DSN=${NEXT_PUBLIC_SENTRY_DSN} \
    NODE_ENV=production

RUN pnpm --filter=saleor-app-payment-stripe build

# ---- runner ---------------------------------------------------------------
# Fresh base (not `deps`/`builder`) so devDependencies and build tooling never end up in the
# final image — only what Next's standalone output tracing copied gets shipped.
FROM base AS runner
ENV NODE_ENV=production \
    PORT=3000 \
    HOSTNAME=0.0.0.0

RUN addgroup --system --gid 1001 nodejs \
  && adduser --system --uid 1001 nextjs

COPY --from=builder --chown=nextjs:nodejs /app/apps/stripe/public ./apps/stripe/public
COPY --from=builder --chown=nextjs:nodejs /app/apps/stripe/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/apps/stripe/.next/static ./apps/stripe/.next/static

USER nextjs
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://localhost:'+(process.env.PORT||3000)+'/api/manifest').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "apps/stripe/server.js"]
