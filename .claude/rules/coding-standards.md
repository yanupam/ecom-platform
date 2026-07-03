# Coding Standards

Apply these when writing or reviewing any code in this repo. When principles conflict, prefer KISS — the simplest thing that passes review wins.

## SOLID (adapted for React/TS)

- **Single Responsibility**: one reason to change per unit. Components render; hooks hold logic/state; `libs/shared/data-access` talks to APIs; `libs/shared/utils` stays pure. If a component fetches, transforms, and renders — split it (custom hook + presentational component).
- **Open/Closed**: extend via props, composition, and `children` — not by adding boolean flags/conditionals to existing components. Prefer a new variant component over `isSpecialCase` props.
- **Liskov Substitution**: components accepting shared types (`@org/shared-models`) must work for every valid value of the type, not just the caller you wrote it for. No `as` casts to dodge this.
- **Interface Segregation**: props take the narrowest shape needed (`Pick<Product, 'id' | 'name'>` or a small local interface), never a whole domain object a component barely uses.
- **Dependency Inversion**: UI depends on abstractions — components call hooks from `data-access`, never `fetch`/axios directly. Services behind interfaces so implementations can swap (mock in tests, real in prod).

## DRY

- Extract on the **third** occurrence, not the second — duplication is cheaper than the wrong abstraction.
- Shared code goes to the right lib: components → `libs/shared/ui`, types → `shared-models`, pure helpers → `shared-utils`, API/query logic → `shared-data-access`. Never copy code between remotes (`apps/*`) — that's what `libs/` is for.
- DRY applies to knowledge, not lines: two functions that look alike but change for different reasons should stay separate.

## KISS

- Prefer plain functions over classes, direct props over context, local state over global state — escalate only when the simple version demonstrably hurts.
- No clever one-liners that need a comment to explain; write the boring version.
- One level of abstraction per function; if you're mixing "what" and "how", split it.

## YAGNI

- Build for today's requirement. No speculative config options, generic "framework" layers, or "we might need it for checkout later" code.
- Don't add a library when ≤30 lines of code does it. Don't create a lib in `libs/` until two consumers exist (or will in the same PR).
- Delete dead code instead of commenting it out — git remembers.

## Repo-specific guardrails

- Respect Nx module boundaries: apps import libs, libs never import apps, remotes never import each other.
- TypeScript strict mode is on — no `any`, no `@ts-ignore`; fix the type instead.
- Every new component/hook/util ships with a Jest test; behavior-level assertions (Testing Library), not implementation details.
- Naming: camelCase for MF remote names (JS global constraint), kebab-case for routes/folders, `PascalCase` for components.
