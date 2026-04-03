# Multi-Vendor Store

Laravel + Inertia + Vue application for a multi-vendor e-commerce platform.

## Tech Stack

- PHP 8.3+
- Laravel 13
- Inertia.js 2
- Vue 3
- Vite 8
- Tailwind CSS
- Laravel Breeze (auth scaffolding)

## Requirements

- PHP 8.3 or newer
- Composer
- Node.js 20+ and npm
- SQLite (default) or MySQL/PostgreSQL

## Quick Start

1. Clone the project and open it in VS Code.
2. Install dependencies and bootstrap the app:

```bash
composer run setup
```

The setup script will:
- install PHP dependencies
- copy `.env` from `.env.example` if needed
- generate app key
- run migrations
- install JS dependencies
- build frontend assets

3. Start the local development services:

```bash
composer run dev
```

This command runs Laravel server, queue worker, logs stream, and Vite in parallel.

## Manual Setup (Alternative)

If you prefer running steps one by one:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
```

## Environment Configuration

The default environment uses SQLite:

```env
DB_CONNECTION=sqlite
```

If you want MySQL or PostgreSQL, update the DB settings in `.env` and run:

```bash
php artisan migrate
```

## Useful Commands

- Run tests:

```bash
composer run test
```

- Run Laravel test suite directly:

```bash
php artisan test
```

- Build frontend assets for production:

```bash
npm run build
```

- Format PHP code:

```bash
./vendor/bin/pint
```

## Project Structure

- `app/` application code (controllers, models, requests, etc.)
- `resources/js/` frontend pages, layouts, and Vue components
- `resources/views/` Blade templates (Inertia root view included)
- `routes/` route definitions
- `database/migrations/` schema migrations
- `tests/` feature and unit tests

## Notes

- Queue driver is configured as `database` by default.
- Session and cache are database-backed in `.env.example`.
- Logs can be tailed with `php artisan pail`.

## License

This project is open source under the MIT License.
