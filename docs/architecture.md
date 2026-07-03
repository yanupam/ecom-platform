# Architecture

Enterprise-style e-commerce platform: Nx monorepo, microfrontends via Webpack Module Federation, polyglot backend microservices.

## Repository layout

```
ecom-platform/
├── apps/                      # Deployable frontend applications
│   ├── shell/                 # Host/container app (port 3000) — owns routing, loads remotes
│   └── productListing/        # Remote microfrontend (port 4202), exposes ./Module
├── libs/                      # Shared, importable libraries (never deployed alone)
│   └── shared/
│       ├── ui/                # Reusable presentational React components (@org/shared-ui)
│       ├── data-access/       # API clients + TanStack Query hooks (@org/shared-data-access)
│       ├── models/            # Domain types shared FE/BE (@org/shared-models)
│       └── utils/             # Pure helper functions (@org/shared-utils)
├── services/                  # Backend microservices (Node.js, Spring Boot) — planned
├── docs/                      # Architecture and decision records
├── nx.json                    # Nx workspace config
├── tsconfig.base.json         # Shared TS compiler options (TS project references setup)
└── package.json               # npm workspaces: apps/*, libs/shared/*
```

## Microfrontend model

- `apps/shell` is the Module Federation **host**. Its `module-federation.config.ts` lists remotes.
- Each remote (e.g. `productListing`) exposes `./Module` from `src/remote-entry.ts`.
- Remote names must be valid JS identifiers (camelCase, no hyphens) — they become global vars.
- New remote: `nx g @nx/react:remote apps/<name> --host=shell` (v23; migrate to `:provider`/`:consumer` later).

## Dependency rules

- `apps/*` may import from `libs/*`; libs never import from apps.
- Remotes must not import from each other — share code through `libs/`.
- Enforced by `@nx/enforce-module-boundaries` (tags can tighten this later).

## Dev workflow

- `nx serve shell` — runs host plus all remotes.
- `nx build shell`, `nx test <project>`, `nx run-many -t lint test build`.
- E2E (Playwright) not set up yet — add per-app with `nx g @nx/playwright:configuration` when needed.
