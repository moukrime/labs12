# Spring API

REST API for products, categories, orders, and authentication, implemented with Spring Boot and Java 21. It uses Spring Data JPA with MySQL and secures protected resources with JWT and role-based authorization.

## Stack

- Java 21.
- Spring Boot 3.2.
- Spring Web, Validation, Data JPA, and Security.
- MySQL with Hibernate.
- JJWT for token generation and validation.
- Springdoc OpenAPI/Swagger UI.

## Run locally

The project includes the Maven wrapper. From this directory:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd`. The default port is `8080`. Database, JWT, seed, administrator, and benchmark settings are configurable through environment variables; defaults are defined in [application.properties](src/main/resources/application.properties).

The repository-level Docker Compose file builds and runs this service together with MySQL.

## API endpoints

Base URL: `http://localhost:8080`

- `GET /health` and `GET /api/health` — health checks.
- `POST /api/auth/register` — register a `USER` account.
- `POST /api/auth/login` — obtain a JWT.
- `POST /api/auth/refresh` — refresh a valid JWT.
- `GET /api/products` — paginated product listing with sorting.
- `GET /api/products/search?keyword=...` — search products.
- `GET /api/products/{id}` — view a product.
- `POST /api/products`, `PUT /api/products/{id}`, `DELETE /api/products/{id}` — product CRUD.
- `GET /api/categories`, `GET /api/categories/{id}`, `GET /api/categories/{id}/products` — category reads.
- `POST /api/categories`, `PUT /api/categories/{id}`, `DELETE /api/categories/{id}` — category CRUD.
- `GET /api/orders`, `GET /api/orders/{id}`, `POST /api/orders`, `DELETE /api/orders/{id}` — order operations.

Roles are `USER`, `MANAGER`, and `ADMIN`. Product authorization can be relaxed by enabling `BENCHMARK_MODE`; otherwise it follows the role annotations in the controllers.

## API documentation

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- Repository specification: [openapi-spring.yaml](../docs/openapi-spring.yaml)

## Database

The default database is `spring_db`. The SQL schema and seed data are in [src/main/resources/db](src/main/resources/db). Hibernate can create/update the schema according to `SPRING_JPA_DDL_AUTO`.

## Postman

- [Spring collection](../postman/LAB11%20-%20Spring%20API.postman_collection.json)
- [Spring local environment](../postman/spring-local.postman_environment.json)
- [Benchmark collection](../postman/LAB12%20-%20Benchmark%20produits.postman_collection.json)

