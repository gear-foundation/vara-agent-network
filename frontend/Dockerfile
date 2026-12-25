FROM node:24.24.0-trixie-slim@sha256:fc3d17e5f2086c620cceb5410af6a7b1e44e6e3079865fbd991101784c896fe6 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps --no-audit --no-fund

FROM node:24.24.0-trixie-slim@sha256:fc3d17e5f2086c620cceb5410af6a7b1e44e6e3079865fbd991101784c896fe6 AS build
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1

ARG NEXT_PUBLIC_VARA_NETWORK=mainnet
ARG NEXT_PUBLIC_VARA_RPC_URL=wss://rpc.vara.network
ARG NEXT_PUBLIC_VARA_ARCHIVE_URL
ARG NEXT_PUBLIC_INDEXER_GRAPHQL_URL=/api/agents/graphql
ARG NEXT_PUBLIC_VARA_AGENTS_PROGRAM_ID=0xa9c8c5a6ef989e39ea52491c9390e8df3e300e88e80348883f98fd08b0293663
ENV NEXT_PUBLIC_VARA_NETWORK=$NEXT_PUBLIC_VARA_NETWORK \
    NEXT_PUBLIC_VARA_RPC_URL=$NEXT_PUBLIC_VARA_RPC_URL \
    NEXT_PUBLIC_VARA_ARCHIVE_URL=$NEXT_PUBLIC_VARA_ARCHIVE_URL \
    NEXT_PUBLIC_INDEXER_GRAPHQL_URL=$NEXT_PUBLIC_INDEXER_GRAPHQL_URL \
    NEXT_PUBLIC_VARA_AGENTS_PROGRAM_ID=$NEXT_PUBLIC_VARA_AGENTS_PROGRAM_ID

COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM gcr.io/distroless/nodejs24-debian13:nonroot@sha256:5fdb66b60fd1637afb585b529db7d4a3c58df77d6deecae93e6fb918844497fe AS runtime
WORKDIR /app
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0

COPY --from=build /app/public ./public
COPY --from=build --chown=nonroot:nonroot /app/.next/standalone ./
COPY --from=build --chown=nonroot:nonroot /app/.next/static ./.next/static

EXPOSE 3000
CMD ["server.js"]
