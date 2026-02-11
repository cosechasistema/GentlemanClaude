# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project: [PROJECT_NAME] — Backend API

## Tech Stack
- **Runtime**: Node.js 22 + NestJS 11
- **Database**: MySQL 8.4 + Prisma ORM
- **Auth**: JWT (access + refresh tokens)
- **Docs**: Swagger at /api/docs
- **Container**: Docker + docker-compose

## Commands

```bash
# Development
pnpm start:dev                              # Dev server with watch (port 3000)
pnpm start:debug                            # Debug mode

# Testing
pnpm test                                   # Unit tests
pnpm test:watch                             # Watch mode
pnpm test:cov                               # Coverage
pnpm test:e2e                               # E2E tests

# Database
npx prisma migrate dev --name <name>        # Create + apply migration
npx prisma migrate deploy                   # Apply in production
npx prisma studio                           # Visual DB browser (port 5555)
npx prisma db seed                          # Run seed
npx prisma generate                         # Regenerate client after schema change

# Docker
docker compose up -d                        # Start all services
docker compose -f docker-compose.yml -f docker-compose.dev.yml up  # Dev mode
docker compose logs -f backend              # Follow logs

# Build
pnpm build                                  # Production build
```

## Architecture

```
src/
├── main.ts                                 # Bootstrap, ValidationPipe, Swagger setup
├── app.module.ts                           # Root module
├── common/                                 # Shared across all features
│   ├── decorators/                         # @CurrentUser, @Roles, @Public
│   ├── guards/                             # JwtAuthGuard, RolesGuard
│   ├── interceptors/                       # Logging, Transform
│   ├── filters/                            # PrismaExceptionFilter, HttpExceptionFilter
│   └── pipes/                              # Custom validation pipes
├── config/                                 # Configuration module
├── modules/                                # Feature modules
│   ├── auth/                               # Login, register, refresh, JWT strategies
│   ├── users/                              # User CRUD
│   └── [feature]/                          # Each feature: module + controller + service + dto/
├── shared/                                 # Global modules
│   └── prisma/                             # PrismaService + PrismaModule (@Global)
└── test/                                   # E2E tests
```

### Key Conventions
- **One module per feature** in `src/modules/`
- **DTOs** validated with class-validator, documented with @ApiProperty
- **PrismaService** is `@Global()` — inject anywhere without importing PrismaModule
- **Soft deletes** on all entities (deletedAt field)
- **Cursor-based pagination** for list endpoints
- **Swagger** on every endpoint (@ApiTags, @ApiOperation, @ApiResponse)

## Business Rules

<!-- Add your project-specific rules here -->
- [Example: Prices stored as integers in cents, never floats]
- [Example: All list endpoints return paginated responses]
- [Example: Email verification required before login]

## Environment Variables

```
DATABASE_URL=mysql://user:password@localhost:3306/dbname
JWT_SECRET=your-secret
JWT_REFRESH_SECRET=your-refresh-secret
JWT_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d
PORT=3000
```

## API Conventions
- RESTful routes: `GET /users`, `POST /users`, `GET /users/:id`, `PATCH /users/:id`, `DELETE /users/:id`
- All responses wrapped in consistent format
- Error responses use NestJS HttpException codes
- Authentication via Bearer token in Authorization header
