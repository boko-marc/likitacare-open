# LikitaCare Open — DevOps Exercise

GitHub repository: [boko-marc/likitacare-open](https://github.com/boko-marc/likitacare-open)

This project is based on the [provided starter repository](https://gitlab.com/maitre.imms/likitacare-open).


![Dashboard](image.png)
## Scope

This repository packages the NestJS API and Angular web application, and adds centralized
logging, Grafana dashboards and an example GitLab CI/CD pipeline. PostgreSQL and the monitor
simulator are intentionally not started or integrated: they are outside the scope of this exercise.

## Architecture

```text
Browser ── HTTP :4200 ──> Nginx serving Angular
                              │ /api/*
                              ▼
                         NestJS API :3000
                              │ container stdout/stderr
                              ▼
Docker socket ──> Grafana Alloy ──> Loki ──> Grafana
```

- **API:** multi-stage Node.js Alpine image running as a non-root user. The health endpoint is
  `GET /api/health`.
- **Web:** Angular production build served by unprivileged Nginx. Nginx proxies `/api/` requests
  to the API service over the Compose network. It uses Docker's internal DNS resolver so it can
  follow API container IP changes.
- **Logging:** Alloy discovers the `api` and `web` containers, collects their Docker logs, removes
  ANSI color codes and extracts NestJS log levels before sending entries to Loki.
- **Grafana:** its Loki data source, API logs dashboard and API error alert are provisioned from
  files under `monitoring/grafana/`.

## Run with Docker Compose

Requirements: Docker Engine and the Docker Compose v2 plugin. No `.env` file is required for the
default ports.

```bash
docker compose up --build -d
docker compose ps
```

Open the following URLs:

| Service | URL | Notes |
|---|---|---|
| Angular web app | <http://localhost:4200> | `/api/` requests are proxied to NestJS |
| API health | <http://localhost:3000/api/health> | Also available through <http://localhost:4200/api/health> |
| Grafana | <http://localhost:3001> | Anonymous Viewer access for local demonstration |


The host ports for the API, web app and Grafana can be changed with `API_HOST_PORT`, `WEB_PORT`
and `GRAFANA_PORT`. For example:

```bash
WEB_PORT=4300 GRAFANA_PORT=3010 docker compose up --build -d
```

Stop the stack with:

```bash
docker compose down
```

## Logs, dashboard and alert

In Grafana, open the provisioned **API logs** dashboard to inspect API log entries and filter by
level. Alloy adds the `service` and `level` labels used by the dashboard and alert.

The provisioned alert **More than 5 API errors in 1 minute** evaluates the Loki query once per
minute and enters the alerting state when the API has more than five `ERROR` log entries in that
window. The alert state is visible in Grafana; no email, chat or webhook notification destination
is configured.

## Local development and tests

Requirements: Node.js 24 or newer and npm.

```bash
npm ci
npm run dev
```

The development server serves Angular on port 4200 and proxies `/api` to the API on port 3000.
Useful checks:

```bash
npm run lint
npm test
npm run test:e2e
npm run build
```

## GitLab CI/CD

The pipeline in [`.gitlab-ci.yml`](.gitlab-ci.yml) runs only for a **push to `main`**:

1. **Validate and lint:** run the API lint and validate the Compose configuration.
2. **Test:** run unit/e2e tests and start the API in Docker to check `/api/health`.
3. **Build:** build and archive the API and web images with Docker Hub-style tags.
4. **Scan:** run Trivy against both image archives; HIGH and CRITICAL vulnerabilities fail the job.
5. **Deploy example:** load and verify the scanned images. Docker Hub push and SSH/Compose commands
   are examples in comments and are not executed, so no remote deployment takes place.

The Docker jobs use Docker-in-Docker and therefore require a GitLab Runner configured to allow
privileged jobs. The pipeline has not been run on a GitLab runner or validated with GitLab CI Lint.

## Design choices and known limitations

- Both application images use multi-stage builds; the runtime containers run as non-root users.
- Application logs go to stdout/stderr so the container logging collector can gather them.
- Grafana and Loki ports are bound to `127.0.0.1`. Grafana anonymous access is enabled for local
  demonstration only; do not expose this configuration to the Internet.
- Alloy needs access to `/var/run/docker.sock` for Docker discovery. The Docker socket is a
  sensitive host interface and should be restricted or replaced with a safer collection method
  in a production environment.
- An Nginx `502 Bad Gateway` was observed after the API container's IP changed. Nginx had cached
  the old service address. Dynamic DNS resolution was added and verified: the web proxy then
  returned `200 OK` from `/api/health`.

## Future improvements

### Angular runtime configuration

Angular environment files are normally included in the JavaScript bundle at build time. If a
future deployment needs to change a public setting, such as the API base URL, without rebuilding
the image, the web server can serve a small `runtime-config.js` file before Angular starts:

```js
window.__APP_CONFIG__ = {
  apiBaseUrl: "/api",
  paymentAPI: "paystack.com"
};
```

Angular can read this global through a typed configuration service or an `InjectionToken`. The
container entrypoint could generate the file from environment variables when the container starts.
This keeps one built image usable in multiple environments. Values exposed on `window` are visible
to every browser user, so they must never contain passwords, tokens or other secrets.

The current application uses the relative `/api` path and Nginx reverse proxy, so it does not need
this runtime configuration yet.



## Verification performed

- `npm run lint`, `npm test` and `npm run test:e2e` passed locally.
- API and web Docker images were built; `/api/health` returned `200 OK` directly and through Nginx.
- The Grafana alert provisioning file was loaded by Grafana, and its Loki query was accepted.
- The GitLab pipeline has not been executed on GitLab; Trivy scanning and the commented remote
  deployment example still need to be exercised in an appropriately configured runner.

See [`AI_USAGE.md`](AI_USAGE.md) for AI tool usage and verification details.
