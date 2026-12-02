# CloudOps Control Center — implementation plan

## Product
A responsive Cloud and DevOps capstone dashboard that makes an application’s delivery lifecycle legible at a glance: deployment health, service status, infrastructure topology, CI/CD stages, monitoring signals, activity, and submission links.

## Design direction
### Three style options
- Midnight Operations — dark observability-console aesthetic with electric cyan signals and graphite surfaces. Probability: 0.06.
- Terminal Garden — restrained editorial dashboard with forest green and warm amber. Probability: 0.04.
- Signal Atlas — high-contrast control-room interface using ink navy, coral alerts, and crisp ivory panels. Probability: 0.08.

**Chosen direction: Signal Atlas.**

- **Design Movement:** Swiss information design translated into a calm SRE control room.
- **Core Principles:** direct labeling, clear status hierarchy, restrained density, and operational confidence.
- **Color Philosophy:** ink navy anchors the workspace; ivory keeps data breathable; coral marks attention without panic; mint signals healthy systems.
- **Layout Paradigm:** a left command rail and asymmetric dashboard canvas with one dominant deployment panel, a topology canvas, and stacked evidence cards.
- **Signature Elements:** numbered navigation rail, coral status pips, and fine-line infrastructure map connectors.
- **Interaction Philosophy:** small, reversible controls reveal detail without turning the dashboard into a settings maze.
- **Animation:** subtle pulse on live status dots, gentle progress transitions, and no ornamental motion that competes with metrics.
- **Typography System:** Manrope for headings and UI, IBM Plex Mono for versions, timestamps, and infrastructure labels.
- **Brand Essence:** the shortest path from commit to confidence for capstone teams. Precise, calm, accountable.
- **Brand Voice:** headlines are operational (“Ship with proof.”); CTAs are concrete (“Open repository”, “View runbook”).
- **Wordmark & Logo:** a compact atlas pin built from two offset brackets, paired with the CloudOps wordmark.
- **Signature Brand Color:** Signal Coral `#F26B5B`.

## Implementation
- React + TypeScript + Vite client served by the initialized Express runtime.
- A single dashboard route (`/`) with responsive navigation and anchored sections for Overview, Services, Pipeline, and Runbook.
- Static demo data is intentionally visible so the public capstone remains useful without requiring user accounts or seeded database rows.
- The existing `/api/health` endpoint remains the unauthenticated container health check.
- `public/manus-routes.json` declares the route manifest.
- Dockerfile, README, and `.github/workflows/ci.yml` document reproducible build, containerization, CI, and deployment handoff.

## Project structure
- `client/src/pages/Home.tsx` — dashboard composition, data cards, topology diagram, pipeline and activity content.
- `client/src/index.css` — Signal Atlas tokens, responsive layout, chart and topology styling.
- `client/src/App.tsx` — route shell and providers.
- `server/_core/index.ts` — Express health endpoint, tRPC, and production/static serving.
- `public/manus-routes.json` — route declarations for the managed site.
- `Dockerfile` — production image build and entrypoint.
- `.github/workflows/ci.yml` — typecheck/build verification on pushes and pull requests.
