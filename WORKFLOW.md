# Workflow: Como trabajar con GentlemanClaude

## Regla de Oro

**SIEMPRE abri Claude Code DENTRO del directorio del proyecto.** Nunca desde una carpeta padre navegando a subdirectorios.

```bash
# ✅ CORRECTO
cd ~/projects/mi-api
claude

# ❌ INCORRECTO
cd ~/projects
claude
> "anda a mi-api y trabajá ahí"
```

---

## Como empezar un proyecto nuevo

### Backend (NestJS + Prisma + MySQL)

```bash
# 1. Crear proyecto
mkdir ~/projects/mi-proyecto-api
cd ~/projects/mi-proyecto-api
nest new . --package-manager pnpm

# 2. Copiar template de CLAUDE.md
cp ~/.claude/GentlemanClaude/examples/backend-nestjs/CLAUDE.md ./CLAUDE.md

# 3. Editar CLAUDE.md — reemplazar [PROJECT_NAME] y agregar business rules

# 4. Inicializar Prisma
npx prisma init --datasource-provider mysql

# 5. Abrir Claude Code
claude
```

### Frontend (Nuxt 4 + Vuetify)

```bash
# 1. Crear proyecto
npx nuxi init mi-proyecto-frontend
cd mi-proyecto-frontend

# 2. Copiar template de CLAUDE.md
cp ~/.claude/GentlemanClaude/examples/frontend-nuxt/CLAUDE.md ./CLAUDE.md

# 3. Editar CLAUDE.md — reemplazar [PROJECT_NAME] y agregar business rules

# 4. Abrir Claude Code
claude
```

### Full Stack (Backend + Frontend juntos)

```bash
~/projects/mi-proyecto/
├── backend/          # cd backend && claude  ← abrir Claude ACÁ
│   ├── CLAUDE.md     # Rules del backend
│   ├── src/
│   └── prisma/
├── frontend/         # cd frontend && claude ← abrir Claude ACÁ
│   ├── CLAUDE.md     # Rules del frontend
│   └── app/
└── docker-compose.yml
```

**Cada parte tiene su propio CLAUDE.md.** Cuando laburas en el backend, abrís Claude en `backend/`. Cuando laburas en el frontend, abrís Claude en `frontend/`.

---

## Las 3 capas de contexto

Cuando Claude Code arranca, lee todo esto automáticamente:

```
Capa 1: ~/.claude/                        ← GLOBAL (personalidad, rules, settings)
  ├── CLAUDE.md                           ← Quien sos, como trabajás
  ├── skills/nestjs/SKILL.md              ← Patterns genéricos de NestJS
  ├── skills/prisma/SKILL.md              ← Patterns genéricos de Prisma
  └── ...                                 ← 17 skills disponibles

Capa 2: ~/.claude/skills/ (auto-detectados) ← SKILLS (se activan solos por contexto)
  → Editando .ts + @Controller?            Se carga nestjs + swagger + typescript
  → Editando .prisma?                      Se carga prisma + mysql
  → Editando .vue + useFetch?              Se carga nuxt-4 + vuetify + typescript
  → Editando Dockerfile?                   Se carga docker

Capa 3: ~/projects/mi-api/CLAUDE.md      ← LOCAL (este proyecto específico)
  → Comandos para correr/testear
  → Arquitectura de carpetas
  → Business rules
  → Variables de entorno
  → Convenciones del equipo
```

| Capa | Responde a | Cambia entre proyectos? |
|------|-----------|------------------------|
| Global | **QUIEN** soy y **COMO** codifico | No — siempre igual |
| Skills | **QUE** patterns uso por tecnología | No — se auto-detectan |
| Local | **DONDE** estoy y **QUE** reglas tiene este proyecto | Sí — único por proyecto |

---

## Tips para sacar el maximo provecho

### 1. El CLAUDE.md del proyecto es tu arma secreta

Cuanto más específico sea tu CLAUDE.md local, mejor labura Claude. No seas vago con las business rules:

```markdown
# ❌ Vago — Claude va a adivinar mal
## Business Rules
- Manejar productos y pedidos

# ✅ Específico — Claude entiende exacto
## Business Rules
- Precios en ARS stored as DECIMAL(10,2)
- Stock diario se resetea a las 00:00
- Pedidos solo entre 6:00-20:00 (throw 400 fuera de horario)
- Descuento 10% si pedido > $5000
- Categorías fijas: pan, facturas, tortas, bebidas, sandwiches
- Soft delete en TODAS las entidades
- Paginación cursor-based en todos los listados
```

### 2. Pedile a Claude que actualice el CLAUDE.md del proyecto

Cuando tomás una decisión arquitectónica durante el desarrollo, pedile que la documente:

```
> "Decidimos usar refresh tokens con rotación. Agregá eso a las business rules del CLAUDE.md"
```

Así la próxima sesión de Claude ya sabe esa decisión sin que repitas nada.

### 3. Los skills se combinan automáticamente

Si estás editando un controller de NestJS con Swagger decorators y Prisma queries, Claude carga los 3 skills juntos:
- `nestjs` → estructura del controller
- `swagger` → decorators de documentación
- `prisma` → queries correctas

No necesitás activar nada manualmente.

### 4. Creá skills nuevos cuando repitas patterns

Si en todos tus proyectos usás el mismo pattern (ej: un módulo de notificaciones push, un sistema de colas con Bull), creá un skill:

```bash
claude
> "/skill-creator crear skill para bull-queue con mis patterns"
```

El skill queda en `~/.claude/skills/` y aplica a TODOS tus proyectos futuros.

### 5. Un proyecto, un terminal, un Claude

No mezcles backend y frontend en la misma sesión de Claude. Cada uno tiene su contexto:

```bash
# Terminal 1 — Backend
cd ~/projects/panaderia/backend && claude

# Terminal 2 — Frontend
cd ~/projects/panaderia/frontend && claude
```

### 6. Primero el CLAUDE.md, después el código

Antes de pedirle a Claude que escriba una sola línea, tené el CLAUDE.md listo con:
- Comandos del proyecto
- Arquitectura de carpetas
- Business rules principales
- Variables de entorno

Es como darle el plano al albañil antes de que arranque a poner ladrillos. Sin plano, improvisa. Con plano, ejecuta.

### 7. Usá los examples como punto de partida, no como dogma

Los templates en `examples/` son un punto de partida. Modificalos según tu proyecto:
- ¿Usás GraphQL en vez de REST? Cambiá las API conventions
- ¿Usás Redis para cache? Agregalo al tech stack
- ¿El equipo usa tabs en vez de spaces? Poné la convención

---

## Estructura recomendada de un proyecto completo

```
~/projects/mi-saas/
├── backend/
│   ├── CLAUDE.md                    # "Soy una API REST con NestJS..."
│   ├── src/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   ├── billing/
│   │   │   └── notifications/
│   │   ├── shared/prisma/
│   │   └── common/guards/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── CLAUDE.md                    # "Soy un frontend Nuxt 4 con Vuetify..."
│   ├── app/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── layouts/
│   │   └── middleware/
│   ├── server/api/
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml               # MySQL + Backend + Frontend
├── docker-compose.dev.yml           # Override para desarrollo
└── .env                             # Variables compartidas
```
