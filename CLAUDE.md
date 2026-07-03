# Project: ecom-platform

## Goal
Enterprise-style learning project — monorepo, microfrontend e-commerce.
Practicing hands-on: React, TS, SCSS, TanStack Query, Webpack, Module Federation, 
web optimizations, Node.js (revision), Spring Boot (learning from scratch).

## Stack decisions
- Monorepo tool: Nx (v23.0.1)
- Frontend: React + TypeScript + SCSS, bundler: Webpack, Module Federation
- E2E: Playwright, Unit: Jest
- Backend (planned): Node.js service + Spring Boot service (polyglot microservices)

## Structure (restructured 2026-07-03 — enterprise layout, see docs/architecture.md)
- apps/shell → MF host (port 3000); apps/productListing → first remote (port 4202) — connected & building
- No e2e apps yet — Nx boilerplate suites removed 2026-07-03 (YAGNI); regenerate with
  @nx/playwright:configuration when real e2e tests are needed (Playwright deps still installed)
- libs/shared/{ui,data-access,models,utils} → @org/shared-* workspace libs
- services/ → placeholder for Node.js + Spring Boot microservices
- npm workspaces: ["apps/*", "libs/shared/*"]; root tsconfig.json references managed by `nx sync`

## Coding standards
Full rules in .claude/rules/ (auto-loaded): coding-standards.md (SOLID/DRY/KISS/YAGNI)
and component-structure.md (folder anatomy, smart/dumb split). Summary:
- Components: one kebab-case folder each with suffix files (.component.tsx + .component.spec.tsx
  always; .hooks.ts/.utils.ts/.constants.ts/.types.ts only when needed); index.ts barrel exports
  public surface only; smart components in features/ own data, dumb components are props-in/JSX-out
- SOLID adapted for React/TS: components render, hooks own logic, data-access owns API calls;
  extend via composition not boolean props; narrow prop types; UI never calls fetch directly
- DRY: extract on 3rd occurrence into the right libs/shared/* lib; never copy code between remotes
- KISS: boring code wins — plain functions, direct props, local state until proven insufficient
- YAGNI: build today's requirement; no speculative libs/config; delete dead code (git remembers)
- Guardrails: Nx module boundaries enforced, strict TS (no any/@ts-ignore), every unit ships with a test

## Known issues hit + fixes
- Empty Nx preset doesn't include @nx/react — installed separately
- typescript 6.0.3 conflicted with @module-federation/enhanced — downgraded to 5.9.3
- Remote/app names must be camelCase (no hyphens) — JS global var constraint
- @nx/react:host and :remote generators are deprecated in v23, removed in v24 
  (should migrate to :consumer / :provider generators eventually)
- VS Code opened at parent react/ folder injected NX_WORKSPACE_ROOT_PATH=react/ into
  terminal env → Nx saw 0 projects. Fix: open ecom-platform as the VS Code workspace
  folder (a stray nx workspace in react/ was also deleted). If it recurs: unset NX_WORKSPACE_ROOT_PATH
- Host generator had run twice → duplicate code in shell app.tsx + duplicate remotes
  entry in module-federation.config.ts; also imported 'product-listing/Module' instead
  of 'productListing/Module' — all fixed
- Static remote 404'd on remoteEntry.js: Nx MF serving assumes outputPath ends with the
  project name (serves dirname(outputPath) + /<remoteName>). Changed build outputPath
  from apps/<app>/dist to dist/apps/<app> for shell + productListing — keep this
  convention for all future remotes

## Next steps
1. Verify shell loads productListing via Module Federation in the browser (nx serve shell)
2. Add more remotes (cart, checkout) as needed
3. Install @tanstack/react-query, wire it up in libs/shared/data-access
4. Scaffold Node.js backend service in services/product-api
5. Scaffold Spring Boot backend service in services/order-api
6. Web optimization pass (lazy loading, code splitting, CWV)

## User context
- Learning by doing — wants hands-on instructions, not just explanations
- Comfortable with terminal/CLI workflows
- Experienced React/TS/Node dev, new to Spring Boot and Module Federation specifics