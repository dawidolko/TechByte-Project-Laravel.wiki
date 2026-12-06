# Getting Started

Pick a variant first: `backend-clear-laravel/` (MySQL, easiest) or `backend/` (Oracle).

## Option A: Docker (MySQL variant)

```bash
git clone https://github.com/dawidolko/TechByte-Project-Laravel.git
cd TechByte-Project-Laravel
cp backend-clear-laravel/.env.example backend-clear-laravel/.env
cd .tools/docker
docker compose up -d
```

The app is served on http://localhost:8080 and MySQL on `localhost:3307`. The development entrypoint deletes `composer.lock`, runs `composer install`, clears caches and runs `php artisan migrate:fresh --seed` on every start. More detail (in Polish) in [`.tools/docker/README.md`](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/.tools/docker/README.md).

## Option B: MySQL variant without Docker

Prerequisites: PHP 8.2+ with Composer (`"php": "^8.2"`), Node.js, MySQL.

```bash
cd TechByte-Project-Laravel/backend-clear-laravel
composer install
cp .env.example .env
php artisan key:generate
```

`.env.example` uses `DB_CONNECTION=mysql` with database `sklepinternetowy` on port 3306. Create the database, set the credentials, then:

```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve        # http://127.0.0.1:8000
```

## Option C: Oracle variant

Prerequisites (README): PHP 8.2 with Composer and the OCI8 extension, an Oracle 19c (or XE) instance, Node.js 18.

```bash
cd TechByte-Project-Laravel/backend
composer install
cp .env.example .env
php artisan key:generate
```

Set the Oracle connection in `.env` (`DB_CONNECTION=oracle`, `DB_HOST`, `DB_PORT` 1521, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_SID`; see [[FAQ]] for `DB_TNS`). Then load the schema, either with the Laravel migrations and seeders:

```bash
php artisan migrate:fresh --seed
```

or with the scripts in [`plsql-oracle19c/`](https://github.com/dawidolko/TechByte-Project-Laravel/tree/main/plsql-oracle19c), in SQL*Plus or SQL Developer, in this order:

```sql
@export.sql             -- tables, constraints, sequences
@export_of_data.sql     -- catalogue and reference data
@procedures.sql         -- procedures, functions, packages
```

`delete.sql` and `clear.sql` tear down or empty the schema for a clean re-run. Start the app with `php artisan serve`.

## Windows start scripts

`backend/start.bat` and `backend-clear-laravel/start.bat` copy `.env.example` to `.env`, run `composer install`, `composer require yajra/laravel-oci8`, `composer require barryvdh/laravel-debugbar --dev`, `php artisan migrate:fresh --seed`, `key:generate`, `storage:link` and open VS Code. They do not start the server.

## Frontend assets

In either backend folder:

| Command | Script |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run build` | `vite build` |

## Tests

```bash
php artisan test
```

Only the default Laravel example tests are present.

## Static prototype

Open `frontend/index.html` in a browser; it needs no server.
