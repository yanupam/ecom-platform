# ecom-platform

Enterprise-style e-commerce platform: **Nx monorepo** + **React microfrontends** (Webpack Module Federation) + polyglot backend microservices (planned).

See [docs/architecture.md](docs/architecture.md) for the full architecture.

## Structure

```
apps/                  # Deployable frontend apps
  shell/               # MF host (port 3000)
  productListing/      # MF remote (port 4202)
libs/shared/           # Shared libraries
  ui/                  # @org/shared-ui — reusable React components
  data-access/         # @org/shared-data-access — API clients + TanStack Query hooks
  models/              # @org/shared-models — shared domain types
  utils/               # @org/shared-utils — pure helpers
services/              # Backend microservices (Node.js, Spring Boot) — planned
docs/                  # Architecture docs
```

## Getting started

```sh
npm install
npx nx serve shell        # host + remotes at http://localhost:3000
```

## Common tasks

```sh
npx nx build shell                  # production build (builds remotes too)
npx nx test shared-ui               # unit tests for one project
npx nx run-many -t lint test build  # everything
npx nx graph                        # visualize the project graph
```

## Adding code

```sh
# New remote microfrontend wired to the shell
npx nx g @nx/react:remote apps/cart --host=shell

# New shared library
npx nx g @nx/react:library libs/shared/checkout-ui --importPath=@org/shared-checkout-ui
```

> Remote names must be camelCase (they become JS global variables — no hyphens).
