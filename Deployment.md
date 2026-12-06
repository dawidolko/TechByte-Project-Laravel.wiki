# Deployment

Two GitHub Actions workflows run on every push to `main` and can be started by hand (`workflow_dispatch`).

## deploy.yml: Laravel app to the server

[`.github/workflows/deploy.yml`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.github/workflows/deploy.yml) has three jobs:

1. **verify** - sets up PHP 8.2, runs `composer install` in `backend-clear-laravel`, copies `.env.example` to `.env`, generates a key, runs `php -l artisan`, `config:clear` and `route:list`, and validates `.tools/docker/docker-compose.prod.yml` with placeholder values.
2. **sekrety** - checks that the secrets `SERVER_IP`, `SERVER_USER` and `SSH_PRIVATE_KEY` exist. If any is missing, the run ends green and the deploy job is skipped.
3. **deploy** - connects over SSH, goes to `/var/www/techbyte`, runs `git fetch` and `git reset --hard origin/main`, stops if `.tools/docker/.env` is missing, then runs `docker compose -f .tools/docker/docker-compose.prod.yml up -d --build` and polls `http://127.0.0.1:8110/` until it answers 200, 301 or 302.

```mermaid
flowchart LR
    A[push to main] --> B[verify]
    A --> C[sekrety: check SSH secrets]
    B --> D{secrets present?}
    C --> D
    D -->|yes| E[SSH: git reset + docker compose prod up]
    D -->|no| F[skip deploy]
    E --> G[nginx on 127.0.0.1:8110]
    G --> H[server reverse proxy: techbyte.dawidolko.pl]
```

### Production stack

[`docker-compose.prod.yml`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.tools/docker/docker-compose.prod.yml) runs:

| Service | Image | Notes |
| --- | --- | --- |
| `mysql` | mysql:8.0 | reduced memory settings, health check |
| `app` | built from `.tools/docker/Dockerfile` (php:8.2-fpm) | mounts `backend-clear-laravel`, starts through `entrypoint.prod.sh` |
| `nginx` | nginx:1.27-alpine | bound to `127.0.0.1:8110` and the Docker bridge only |

Ports 80/443 and TLS are handled by a reverse proxy on the server, outside this repository. [`entrypoint.prod.sh`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.tools/docker/entrypoint.prod.sh) runs `composer install --no-dev` without touching the lockfile, `php artisan migrate --force`, seeds when needed, links storage and caches config, routes and views. Unlike the development entrypoint it never runs `migrate:fresh`.

## static.yml: prototype to GitHub Pages

[`.github/workflows/static.yml`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.github/workflows/static.yml) uploads the `frontend/` folder as a Pages artifact and deploys it with `actions/deploy-pages`.

## Secrets and environment variables

GitHub secrets used by `deploy.yml`:

| Name | Purpose |
| --- | --- |
| `SERVER_IP` | Host to deploy to |
| `SERVER_USER` | SSH user |
| `SSH_PRIVATE_KEY` | SSH key for the deploy user |

Server file `.tools/docker/.env` (template: [`.tools/docker/.env.example`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.tools/docker/.env.example)):

| Name | Purpose |
| --- | --- |
| `DB_ROOT_PASSWORD` | MySQL root password (required) |
| `DB_DATABASE` | Database name (default `techbyte`) |
| `DB_USERNAME` | Database user (default `techbyte`) |
| `DB_PASSWORD` | Database user password (required) |

Application `.env` (from `.env.example` in each backend): the standard Laravel set (`APP_*`, `LOG_*`, `DB_*`, `SESSION_*`, `CACHE_*`, `REDIS_*`, `MAIL_*`, `AWS_*`, `VITE_APP_NAME`). The Oracle variant also reads `DB_SID` and optionally `DB_TNS`, `DB_CHARSET`, `DB_PREFIX`, `DB_SCHEMA_PREFIX` and `DB_SESSION_MODE` (`backend/config/database.php`).

## Local development stack

[`docker-compose.yml`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.tools/docker/docker-compose.yml) runs the same three services for development: Nginx on port 8080, MySQL on 3307. Its entrypoint resets the database with `migrate:fresh --seed` on every start.
