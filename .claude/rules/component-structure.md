# Component & Folder Structure

Follow this structure for all React code in `apps/*` and `libs/shared/ui`. One folder per component/feature, kebab-case folder names, suffix-based file names.

## App-level layout (each remote/host under `src/`)

```
src/
├── app/                        # wiring only: routes, providers, MF remote-entry
├── features/                   # SMART (container) components — one folder per feature
├── components/                 # app-local DUMB components reused across features
├── hooks/                      # app-wide hooks (not tied to one feature)
├── utils/                      # app-wide pure helpers
├── constants/                  # app-wide constants (routes, config keys)
└── assets/
```

## Component folder anatomy (the suffix convention)

```
features/product-list/
├── product-list.component.tsx       # the component itself (required)
├── product-list.component.spec.tsx  # its test (required)
├── product-list.hooks.ts            # feature hooks: queries, state, handlers
├── product-list.utils.ts            # pure helpers used only by this feature
├── product-list.constants.ts        # constants used only by this feature
├── product-list.types.ts            # local types/interfaces (not shared domain types)
├── product-list.module.scss         # scoped styles
├── components/                      # dumb subcomponents used ONLY by this feature
│   └── product-card/
│       ├── product-card.component.tsx
│       ├── product-card.component.spec.tsx
│       └── product-card.module.scss
└── index.ts                         # barrel: export only the public surface
```

Rules:

- **Create files only when needed (YAGNI).** Every component gets `.component.tsx` + `.component.spec.tsx`; add `.utils.ts` / `.constants.ts` / `.hooks.ts` / `.types.ts` only when there's content for them. No empty placeholder files.
- **`index.ts` barrels export the smart component and public types only** — never the internals (utils, constants, subcomponents). Import via the barrel from outside; import files directly inside the folder.
- **Promotion path**: subcomponent used by 2+ features → move to app `components/`; used by 2+ apps → move to `libs/shared/ui`. Same for utils/constants (→ `shared-utils`) and types (→ `shared-models`). Move on the second consumer, not before.

## Smart vs dumb components

- **Smart (container)** — lives in `features/`. Owns data fetching (hooks from `@org/shared-data-access`), state, routing params, and handlers. Renders dumb components. Little to no markup of its own.
- **Dumb (presentational)** — lives in `components/` (feature-local, app-level, or `libs/shared/ui`). Props in, JSX out: no data fetching, no global state, no router access. All events surface as `onX` callback props. These are the easy-to-test, easy-to-reuse pieces.
- A route always lands on a smart component; a smart component never reaches into another feature's folder — shared needs go through `libs/`.

## Naming

- Folders and files: kebab-case (`product-card.component.tsx`); component export: PascalCase (`ProductCard`).
- Hooks named `useX` (`useProductList`) even when they live in `.hooks.ts`.
- Test files mirror the file they test: `product-list.utils.spec.ts` tests `product-list.utils.ts`.
