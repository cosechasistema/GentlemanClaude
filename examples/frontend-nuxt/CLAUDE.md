# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project: [PROJECT_NAME] — Frontend

## Tech Stack
- **Framework**: Nuxt 4
- **UI Library**: Vuetify 3
- **Language**: TypeScript (strict)
- **State**: Pinia (complex state) + useState (simple state)
- **Validation**: Zod
- **Container**: Docker

## Commands

```bash
# Development
pnpm dev                                    # Dev server (port 3000)
pnpm dev --host                             # Expose to network

# Build
pnpm build                                  # Production build (.output/)
pnpm generate                               # Static site generation
pnpm preview                                # Preview production build

# Type checking
pnpm typecheck                              # TypeScript validation
pnpm postinstall                            # Regenerate Nuxt types

# Testing
pnpm test                                   # Run tests
pnpm test:e2e                               # Playwright E2E

# Docker
docker compose up -d                        # Start production
docker compose -f docker-compose.yml -f docker-compose.dev.yml up  # Dev mode
```

## Architecture

```
app/
├── components/                             # Auto-imported Vue components
│   ├── common/                             # Shared (AppHeader, AppFooter, ConfirmDialog)
│   ├── [feature]/                          # Feature-specific components
│   └── forms/                              # Reusable form components
├── composables/                            # Auto-imported composables
│   ├── useAuth.ts                          # Authentication state + methods
│   ├── useApi.ts                           # $fetch wrapper with auth headers
│   └── use[Feature].ts                     # Feature-specific composables
├── layouts/                                # Layouts
│   ├── default.vue                         # Main layout (app-bar + drawer + main)
│   ├── auth.vue                            # Login/register layout (no sidebar)
│   └── blank.vue                           # No chrome
├── middleware/                              # Route middleware
│   ├── auth.ts                             # Redirect to /login if not authenticated
│   └── guest.ts                            # Redirect to / if already authenticated
├── pages/                                  # File-based routing
│   ├── index.vue                           # Dashboard
│   ├── login.vue                           # Login page
│   ├── [feature]/
│   │   ├── index.vue                       # List view (v-data-table-server)
│   │   └── [id].vue                        # Detail/edit view
├── plugins/                                # Nuxt plugins
│   └── api.ts                              # $fetch.create with auth interceptor
├── stores/                                 # Pinia stores (if using Pinia)
│   └── auth.ts                             # Auth store
├── utils/                                  # Auto-imported utilities
│   ├── validation.ts                       # Shared Vuetify validation rules
│   └── formatters.ts                       # Date, currency, etc.
└── app.vue                                 # Root component
server/
├── api/                                    # BFF endpoints (proxy to backend)
└── middleware/                              # Server middleware (use sparingly)
```

### Key Conventions
- **`app/` directory structure** (Nuxt 4 standard)
- **useFetch** for component data loading (SSR + client)
- **$fetch** only in event handlers (button clicks, form submits)
- **v-data-table-server** for all list pages (server-side pagination)
- **v-form with :rules** for all forms (reusable rules in utils/validation.ts)
- **Vuetify theming** configured in nuxt.config.ts
- **Layouts**: default (with nav), auth (no nav), blank
- **Middleware**: auth.ts on all protected pages via definePageMeta

## Data Fetching Rules
- Component setup → `useFetch()` or `useAsyncData()`
- Button click / form submit → `$fetch()`
- Need lazy loading → `useLazyFetch()`
- NEVER use `$fetch` in component setup (causes double fetch)

## Business Rules

<!-- Add your project-specific rules here -->
- [Example: All list pages use server-side pagination with v-data-table-server]
- [Example: Forms always show validation on submit, not on blur]
- [Example: Dark mode is default, toggle persisted in cookie]

## Environment Variables

```
NUXT_PUBLIC_API_BASE=http://localhost:3001
NUXT_PUBLIC_APP_NAME=My App
```

## API Integration
- Backend runs on port 3001, frontend on port 3000
- Auth token stored in cookie (SSR-compatible)
- API plugin (`plugins/api.ts`) auto-attaches Authorization header
- 401 responses redirect to /login
