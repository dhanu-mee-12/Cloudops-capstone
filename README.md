# CloudOps Control Center

A responsive Cloud and DevOps capstone dashboard built with React, TypeScript, Vite, Express, and Docker. It presents deployment health, service status, infrastructure topology, CI/CD stages, monitoring signals, activity, and a runbook in one control-room interface.

## Run locally

```bash
pnpm install
pnpm dev
```

The app listens on `http://localhost:3000`.

## Production

```bash
pnpm build
pnpm start
```

The included `Dockerfile` builds the client and server into a production image. The `/api/health` endpoint returns `{ "status": "ok" }` for container readiness checks.

## CI/CD

`.github/workflows/ci.yml` runs the TypeScript check and production build on pushes and pull requests. The deployment panel in the app documents the intended flow: GitHub → build → test → Docker → deploy → monitor.

## Capstone evidence

The dashboard includes an infrastructure topology covering the application, edge, compute, data, and observability layers; service health for frontend, API, database, cache, and worker signals; a pipeline from source through monitor; and an operational runbook covering architecture, Docker, CI/CD, observability, and incident response.
