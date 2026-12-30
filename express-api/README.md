# Express API

REST API for products and categories, implemented with Node.js and Express. It uses MySQL for persistence, bcrypt for password hashing, and JWT access/refresh tokens for authentication.

## Stack

- Node.js 20 runtime in Docker.
- Express 4.
- MySQL through `mysql2`.
- JWT authentication with `jsonwebtoken`.
- Request validation with `express-validator`.
- OpenAPI/Swagger UI.

## Run locally

From this directory, install dependencies and start the API:

```bash
npm install
npm start
```

Development mode uses nodemon:

```bash
npm run dev
```

The default port is `3000`. Configure it and the database connection through `.env`; see [.env.example](.env.example). The root Docker Compose file provides the expected container settings automatically.

## API endpoints

Base URL: `http://localhost:3000`

- `GET /health` — health check.
- `POST /api/auth/register` — register a user.
- `POST /api/auth/login` — obtain access and refresh tokens.
- `POST /api/auth/refresh` — refresh a token.
- `GET /api/auth/me` and `DELETE /api/auth/me` — inspect or delete the authenticated user.
- `GET /api/products` and `GET /api/products/:id` — list or view products.
- `POST /api/products`, `PUT/PATCH /api/products/:id`, `DELETE /api/products/:id` — product CRUD.
- `POST /api/products/with-category` — create a product with its category.
- `GET /api/categories` and `GET /api/categories/:id` — list or view categories.
- `POST /api/categories`, `PUT/PATCH /api/categories/:id`, `DELETE /api/categories/:id` — category CRUD.

Product and category write authorization depends on the configured authentication and benchmark mode. See `src/middlewares/auth.js` and `src/routes/` for the exact rules.

## API documentation

- Swagger UI: `http://localhost:3000/api-docs`
- OpenAPI JSON: `http://localhost:3000/api-docs.json`
- Source specification: [openapi.yaml](openapi.yaml)

## Database

The application uses the `product_db` database. The schema and seed files are in [database](database), while the shared Compose initialization is in the repository-level [database](../database) directory.

## Postman

- [Express collection](../postman/LAB11%20-%20Express%20API.postman_collection.json)
- [Express local environment](../postman/express-local.postman_environment.json)
- [Benchmark collection](../postman/LAB12%20-%20Benchmark%20produits.postman_collection.json)

