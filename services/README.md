# services/

Backend microservices (polyglot). Not managed by Nx yet — each service owns its own build.

Planned:

- `product-api/` — Node.js service (products, search)
- `order-api/` — Spring Boot service (cart, checkout, orders)

Conventions:

- One folder per service, self-contained (own package.json / pom.xml or build.gradle).
- Expose REST APIs consumed by the frontend via TanStack Query in `libs/shared/data-access`.
- Shared API request/response types live in `libs/shared/models` so frontend and Node services stay in sync.
