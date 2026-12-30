# Laravel API

REST API for products, categories, customers, orders, and authentication, implemented with Laravel. It uses MySQL for persistence, Laravel Sanctum for API tokens, policies/abilities for authorization, and L5 Swagger for OpenAPI documentation.

## Stack

- PHP 8.3+.
- Laravel 13.
- Laravel Sanctum.
- MySQL through Eloquent.
- L5 Swagger/OpenAPI.
- Vite for the optional frontend asset pipeline.

## Run locally

Install PHP and frontend dependencies, configure `.env`, then use the Laravel development workflow:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

The default local URL is `http://127.0.0.1:8000`. The root Docker Compose setup uses PHP-FPM behind Nginx and exposes the service at `http://localhost:8000`.

## API endpoints

Base API URL: `http://localhost:8000/api`

- `POST /auth/register`, `POST /auth/login` — register and authenticate.
- `GET /auth/me`, `POST /auth/logout` — authenticated account operations.
- `GET /health` — health check.
- `GET /products`, `GET /products/{product}` — product reads.
- `POST /products`, `PUT/PATCH /products/{product}`, `DELETE /products/{product}` — product CRUD.
- `GET /categories`, `GET /categories/{category}` — category reads.
- `POST /categories`, `PUT/PATCH /categories/{category}`, `DELETE /categories/{category}` — category CRUD.
- `GET /customers`, `POST /customers`, `GET /customers/{customer}`, `PUT/PATCH /customers/{customer}`, `DELETE /customers/{customer}` — customer CRUD.
- `GET /orders`, `POST /orders`, `GET /orders/{order}` — order operations.

In normal mode, protected routes require a Sanctum token. Product writes are intentionally public when `BENCHMARK_MODE=true` for performance measurements. Order and category operations remain protected by authentication and token abilities/authorization rules.

## API documentation

- Swagger UI: `http://localhost:8000/api/documentation`
- Generated JSON: `http://localhost:8000/docs/api-docs.json`
- Generated YAML: `http://localhost:8000/docs/api-docs.yaml`
- Repository specifications: [openapi-laravel.yaml](../docs/openapi-laravel.yaml) and [openapi-laravel.json](../docs/openapi-laravel.json)

## Database

The default database is `ecommerce`. Migrations are in [database/migrations](database/migrations), and seeders/factories are in [database/seeders](database/seeders) and [database/factories](database/factories).

## Postman

- [Laravel collection](../postman/LAB11%20-%20Laravel%20API.postman_collection.json)
- [Laravel local environment](../postman/laravel-local.postman_environment.json)
- [Benchmark collection](../postman/LAB12%20-%20Benchmark%20produits.postman_collection.json)

