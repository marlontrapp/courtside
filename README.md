# Courtside (CourtControl)

Courtside is a tennis court booking and club scheduling app. Players can find courts and manage reservations; club staff can manage courts, schedules, and booking rules.

## Repository layout

| Path | What it contains |
| --- | --- |
| [`BE/`](BE/README.md) | Django REST API, PostgreSQL models and migrations, Celery tasks, and local development tooling. Domain code lives in `BE/apps/`; the [OpenAPI schema](BE/docs/openapi.yaml) documents the API. |
| [`FE/`](FE/README.md) | React and TypeScript app built with Vite. Routes, booking screens, API calls, and shared UI components live in `FE/src/`. |

The apps have separate dependencies. During development, Vite proxies `/api` and `/api-auth` to Django so session and CSRF cookies stay on the frontend's origin.

## Run locally

The backend needs Python 3.10+ (3.13 recommended), GNU Make, and PostgreSQL 14+ with the contrib extensions. Redis is optional for local development; periodic Celery tasks require it. The frontend uses Node 24 (`FE/.nvmrc`).

In one terminal, from the repository root:

```sh
cp BE/.env.example BE/.env
make -C BE run
```

This starts a private PostgreSQL instance, applies migrations, loads demo data, and serves Django at <http://127.0.0.1:8000>. Check <http://127.0.0.1:8000/health/> to verify it is up. See the [backend guide](BE/README.md) for Docker Compose and seed data details.

In a second terminal:

```sh
cd FE
nvm use   # if you use nvm; otherwise use your Node 24 installation
npm ci
npm run dev
```

Open <http://localhost:5173/login> and sign in with the local demo account `ana@example.com` / `player123`.

If you are moving an existing backend checkout into this layout, copy your local `.env` into `BE/`. To reuse an existing local database or virtual environment from the repository root, set `PG_HOME` and `VENV_DIR` to their absolute paths when running `make -C BE run`.

## Checks

From the repository root:

```sh
make -C BE test
npm --prefix FE run lint
npm --prefix FE test
npm --prefix FE run build
```

## License

[Apache License 2.0](LICENSE). See the [backend notice](BE/NOTICE) and [frontend notice](FE/NOTICE) for attribution.
