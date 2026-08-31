# Architecture

## System architecture

Reward Goals follows a client-server architecture:

```text
Mobile Application
       |
       | REST API
       v
NestJS Backend
       |
       | Prisma
       v
PostgreSQL
```

The mobile application owns presentation, user interaction, local UI state, and communication with the API.

The backend owns authentication, authorization, validation, business rules, authoritative goal state, and persistence. The mobile client is not trusted to decide ownership, permissions, or business-critical state.

## Monorepo

The project is organized as a pnpm workspace:

```text
reward-goals/
├── apps/
│   ├── api/
│   └── mobile/
├── packages/
├── pnpm-workspace.yaml
└── package.json
```

### `apps/mobile`

The React Native application, built with Expo and TypeScript. Its current
application foundations include Expo Router, React Native Unistyles, TanStack
React Query, React Hook Form, Zod, Expo SecureStore, and Callstack native bottom
tabs. Expo Router owns route state; platform-specific tab adapters provide
native iOS/Android navigation and a JavaScript web fallback without duplicating
navigation state.

### `apps/api`

The REST API, built with NestJS and TypeScript.

### `packages`

Reserved for code or configuration that provides genuine value when shared between workspace applications. Shared packages should not be introduced before a real shared need exists.

## Boundaries

The architecture favors explicit boundaries over premature abstraction:

- clients send requests but do not establish authoritative domain state;
- the API validates all external input;
- persistence concerns stay behind backend services;
- shared code is introduced only where ownership and reuse are clear.

Prisma and PostgreSQL are current persistence implementation details. Committed
migrations define the user and refresh-session foundation, while the API owns
authentication, token rotation, validation, and persistence access.

The finalized [Goal Domain Contract](Goal-Domain-Contract) extends these
boundaries. Goal persistence and the authenticated API are implemented: the
backend owns Goal lifecycle, resource ownership, progress history, and
authoritative derived state. The mobile application now reads that state through
feature-owned authenticated queries and presents Goal lists and details without
becoming the source of truth. Feature-owned mutations submit Goal creation,
editing, archival, restoration, abandonment, and count-progress actions while
the API remains authoritative. The Dashboard feature owns its authenticated,
date-aware summary query and maps server data into presentation models without
duplicating Goal or Reward state locally.
