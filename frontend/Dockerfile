FROM node:24.24.0-trixie-slim@sha256:dba4ec110a0d6a2f5c030319586a231e634325e344b80577e25f9cbf303aa6f7 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps --no-audit --no-fund

FROM node:24.24.0-trixie-slim@sha256:dba4ec110a0d6a2f5c030319586a231e634325e344b80577e25f9cbf303aa6f7 AS build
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

FROM gcr.io/distroless/nodejs24-debian13:nonroot@sha256:205ca5a5517c7c6177471aa27774daa918e87e291796688877eded3b01e3f8b6 AS runtime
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
