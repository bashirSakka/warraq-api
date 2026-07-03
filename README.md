# Warraq — API

The backend for Warraq (ورّاق), a bilingual (Arabic/English) digital book marketplace where publishers sell or rent books and readers buy, rent, or read for free. Built with Laravel, paired with the [`warraq-web`](https://github.com/bashirSakka/warraq-web) React frontend.

## Tech stack

- **Laravel 13** (API-only)
- **Laravel Sanctum** — cookie-based SPA authentication (not bearer tokens)
- **spatie/laravel-permission** — roles: `reader`, `publisher`, `admin`
- SQLite for local development (`DB_CONNECTION=sqlite`)

## Prerequisites

- PHP 8.3+, Composer
- A running instance of [`warraq-web`](https://github.com/bashirSakka/warraq-web) (or any frontend) to authenticate against, since auth is cookie/session-based, not token-based

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite   # if using the default sqlite connection
php artisan migrate --seed
php artisan serve
```

### Environment variables

Beyond the Laravel defaults, this app relies on:

```
SANCTUM_STATEFUL_DOMAINS=localhost,localhost:3000,localhost:5173,localhost:8000,127.0.0.1,127.0.0.1:5173,127.0.0.1:8000,::1
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

`SANCTUM_STATEFUL_DOMAINS` must include whatever origin the frontend runs on, or requests from it won't be treated as first-party (no session cookie, CSRF checks fail). `CORS_ALLOWED_ORIGINS` feeds `config/cors.php`, which has `supports_credentials: true` — required for cookie-based auth to work cross-origin.

## Auth

- `POST /api/register` — creates a user, assigns the `reader` role, logs them in (session-based)
- `POST /api/login`
- `POST /api/logout` (requires `auth:sanctum`)
- `GET /api/user` (requires `auth:sanctum`)

Clients must call `GET /sanctum/csrf-cookie` before `register`/`login` to get a CSRF cookie, and send it back via the `X-XSRF-TOKEN` header (axios with `withXSRFToken: true` handles this automatically).

## Roles

Seeded via `database/seeders/RolePermissionSeeder.php`:

- `reader` — default role on registration
- `publisher` — a separate upgrade step for an existing reader (not chosen at signup)
- `admin`

## Related

- [`warraq-web`](https://github.com/bashirSakka/warraq-web) — the React frontend this API serves.
