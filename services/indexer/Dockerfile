FROM node:24.22.3-trixie-slim@sha256:4d00acb4bcc42c454c4eb801526f7ad7f772ea3bd4fd168c5cc2e384abcbb9d4 AS build
WORKDIR /app
COPY services/indexer/package.json services/indexer/package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY services/indexer/tsconfig.json ./tsconfig.json
COPY services/indexer/src ./src
RUN npm run build \
 && npm prune --omit=dev --no-audit --no-fund

FROM gcr.io/distroless/nodejs24-debian13:nonroot@sha256:5fdb66b60fd1637afb585b529db7d4a3c58df77d6deecae93e6fb918844497fe AS runtime
WORKDIR /app
ENV NODE_ENV=production \
    API_PORT=4350

COPY --from=build /app/package.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/lib ./lib
COPY services/indexer/drizzle ./drizzle
COPY programs/agents-network/client/agents_network_client.idl ./idl/agents_network_client.idl

EXPOSE 4350
CMD ["lib/api/main.js"]
