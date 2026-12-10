FROM node:24-alpine AS build

WORKDIR /workspace
COPY package.json package-lock.json ./
COPY apps/api/package.json apps/api/package.json
COPY apps/web/package.json apps/web/package.json
COPY packages/contracts/package.json packages/contracts/package.json
RUN npm ci --workspace=@starter/web --workspace=@starter/contracts --include-workspace-root=false

COPY apps/web apps/web
COPY packages/contracts packages/contracts
RUN npm run build --workspace=@starter/web

FROM nginxinc/nginx-unprivileged:alpine

COPY apps/web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /workspace/apps/web/dist/web/browser /usr/share/nginx/html

EXPOSE 8080
