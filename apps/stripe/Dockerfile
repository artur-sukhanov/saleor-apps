# Production image for apps/stripe.
#
# Build from the MONOREPO ROOT (not this directory) so the build context can reach packages/*:
#   docker build -f apps/stripe/Dockerfile -t saleor-app-stripe .
#
# See apps/stripe/docs/configuration.md#production-docker-image for full docs, including which
# env vars are required at `docker run` time.

ARG NODE_VERSION=24-alpine

# ---- base -------------------------------------------------------------
FROM node:${NODE_VERSION} AS base
# libc6-compat is required for sharp's prebuilt binaries to work on Alpine (musl).
RUN apk add --no-cache libc6-compat
RUN corepack enable
WORKDIR /app

# ---- deps ---------------------------------------------------------------
# Only copy workspace manifests first, so this (slow) layer is cached unless a
# package.json or the lockfile actually changes.
FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY apps/stripe/package.json ./apps/stripe/package.json
COPY packages/app-problems/package.json ./packages/app-problems/package.json
COPY packages/errors/package.json ./packages/errors/package.json
COPY packages/eslint-config/package.json ./packages/eslint-config/package.json
COPY packages/logger/package.json ./packages/logger/package.json
COPY packages/otel/package.json ./packages/otel/package.json
COPY packages/react-hook-form-macaw/package.json ./packages/react-hook-form-macaw/package.json
COPY packages/sentry-utils/package.json ./packages/sentry-utils/package.json
COPY packages/shared/package.json ./packages/shared/package.json
COPY packages/trpc/package.json ./packages/trpc/package.json
COPY packages/typescript-config/package.json ./packages/typescript-config/package.json
COPY packages/ui/package.json ./packages/ui/package.json
COPY packages/webhook-utils/package.json ./packages/webhook-utils/package.json
RUN pnpm install --frozen-lockfile

# ---- builder ------------------------------------------------------------
FROM deps AS builder
COPY . .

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
