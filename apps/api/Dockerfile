FROM node:24-alpine AS dependencies

WORKDIR /workspace
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/package.json
COPY apps/web/package.json apps/web/package.json
COPY packages/contracts/package.json packages/contracts/package.json
RUN npm ci --workspace=@starter/api --workspace=@starter/contracts --include-workspace-root=false

FROM dependencies AS build
COPY apps/api apps/api
COPY packages/contracts packages/contracts
RUN npm run build --workspace=@starter/api

FROM node:24-alpine AS production-dependencies

WORKDIR /workspace
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/package.json
COPY apps/web/package.json apps/web/package.json
COPY packages/contracts/package.json packages/contracts/package.json
RUN npm ci --omit=dev --workspace=@starter/api --workspace=@starter/contracts --include-workspace-root=false

FROM node:24-alpine AS runtime

ENV NODE_ENV=production \
    API_PORT=3000
WORKDIR /workspace
COPY --from=production-dependencies --chown=node:node /workspace/node_modules ./node_modules
COPY --from=production-dependencies --chown=node:node /workspace/apps/api/package.json ./apps/api/package.json
COPY --from=production-dependencies --chown=node:node /workspace/packages/contracts ./packages/contracts
COPY --from=build --chown=node:node /workspace/apps/api/dist ./apps/api/dist

USER node
EXPOSE 3000
CMD ["node", "apps/api/dist/main.js"]
