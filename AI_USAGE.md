# AI Usage

## Tool used

GitHub Copilot in VS Code was used as an AI assistant during this DevOps exercise.

## How it was used

AI assistance was used to:

- understand the starter repository and map the requested work to its NestJS and Angular apps;
- help draft and refine the Dockerfiles, Docker Compose configuration, Nginx proxy, and the
  Loki/Alloy/Grafana provisioning;
- help create the GitLab CI pipeline and the Grafana API error alert;
- investigate the Nginx `502 Bad Gateway` and explain the stale Docker service IP issue;
- prepare and review the English project documentation.

The project scope and final choices were reviewed during the work. PostgreSQL and the monitor
simulator were left out because they are not required by the exercise. Docker Hub publishing and
SSH deployment commands are examples only and are not executed by the pipeline.

## What was verified

- Local lint, unit tests and API e2e tests passed.
- Docker images were built, and the API health endpoint was checked directly and through the Nginx
  proxy.
- Grafana loaded the provisioned alert rule, and Loki accepted its query.
- YAML files were parsed locally.

No GitLab runner pipeline or GitLab CI Lint validation was performed. Trivy is configured in the
pipeline, but its image scans have not yet been run in GitLab. Docker Hub credentials, SSH keys and
other secrets were not added to the repository.
