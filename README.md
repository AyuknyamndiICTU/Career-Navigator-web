# Career Navigator

Career Navigator is a web platform for students to explore career opportunities. It combines a Next.js web application with a NestJS API and supports job discovery, mentorship, CV management, AI-assisted career tools, messaging, and administrative analytics.

## Repository layout

- `apps/api` — NestJS REST API, Prisma data access, and background workers
- `apps/web/web-ui` — Next.js web application
- `packages/cv-parser` — shared rule-based CV parser
- `infra/docker` — local and production Docker Compose configurations

## Run locally

Use Node.js 24 (see `.nvmrc`), npm, and Docker Compose. The simplest way to start the application and its supporting services is:

```sh
docker compose -f infra/docker/docker-compose.yml up -d --build --wait
```

For application URLs, ports, and environment configuration, see [`infra/docker/README.md`](infra/docker/README.md). API and web environment templates are available in `apps/api/.env.example` and `apps/web/.env.example`. Cloud AI features require provider credentials; do not commit real credentials.

To run the workspace dev servers instead of the full Docker app, configure the required backing services and API environment variables using the templates above, then run:

```sh
npm ci
npm run dev
```

The root scripts run across the npm workspaces. Available checks include:

```sh
npm run build
npm run lint
npm test
npm run typecheck
```

API end-to-end tests can be run with:

```sh
npm run test:e2e -w api -- --runInBand
```

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
