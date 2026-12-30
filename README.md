# Labs 12 — API comparison and benchmark

This repository contains three implementations of a product/e-commerce REST API:

| Project | Technology | Default URL | Main documentation |
| --- | --- | --- | --- |
| [Express API](express-api/README.md) | Node.js, Express, MySQL, JWT | `http://localhost:3000` | `http://localhost:3000/api-docs` |
| [Spring API](spring-api/README.md) | Spring Boot, Java 21, JPA, MySQL, JWT | `http://localhost:8080` | `http://localhost:8080/swagger-ui.html` |
| [Laravel API](laravel-api/README.md) | Laravel, PHP 8.3+, Sanctum, MySQL | `http://localhost:8000` | `http://localhost:8000/api/documentation` |

The APIs expose authentication, products, categories, and—depending on the implementation—customers and orders. They share a MySQL service and can be started together with Docker Compose.

## Repository layout

- `express-api/` — Express implementation.
- `spring-api/` — Spring Boot implementation.
- `laravel-api/` — Laravel implementation.
- `database/` — MySQL initialization, schemas, seeds, and benchmark datasets.
- `docs/` — OpenAPI documents.
- `jmeter/` — JMeter plans and product ID data.
- `postman/` — Postman collections and local environments.
- `scripts/` — benchmark reset, execution, and result-analysis utilities.
- `docker-compose.yml` — shared MySQL and API services.

## Start the complete stack

1. Copy `.env.example` to `.env` and adjust credentials or ports as needed.
2. Start the services:

   ```bash
   docker compose up -d --build
   ```

3. Check the API health endpoints:

   ```text
   Spring:  http://localhost:8080/health
   Express: http://localhost:3000/health
   Laravel: http://localhost:8000/health
   ```

The Laravel application is served through the `laravel-nginx` service. The default Compose configuration enables `BENCHMARK_MODE`; set it to `false` when you want normal authentication rules for product writes.

## Postman

Import the collection matching the API you want to exercise:

- [Express API collection](postman/LAB11%20-%20Express%20API.postman_collection.json)
- [Spring API collection](postman/LAB11%20-%20Spring%20API.postman_collection.json)
- [Laravel API collection](postman/LAB11%20-%20Laravel%20API.postman_collection.json)
- [LAB12 benchmark collection](postman/LAB12%20-%20Benchmark%20produits.postman_collection.json)

The local environment files are available for [Express](postman/express-local.postman_environment.json), [Spring](postman/spring-local.postman_environment.json), and [Laravel](postman/laravel-local.postman_environment.json).

## Benchmarking

The benchmark compares read, write, and mixed product workloads across the three APIs using JMeter. The plans are in `jmeter/`, while the shell and PowerShell runners are in `scripts/`.

Example commands are documented by the scripts themselves; benchmark execution requires the stack to be running, Apache JMeter, and the product data to be initialized. Results are written to `results/` and are not part of the source API projects.

## Configuration and security

The committed environment examples contain development-only credentials and JWT secrets. Replace them before using the stack outside a local environment. Keep `.env` files and generated benchmark results out of version control.

