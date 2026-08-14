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

The React Native application, built with Expo and TypeScript.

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

Prisma and PostgreSQL are part of the planned persistence architecture and will become current implementation details when their schema and migrations are added to the repository.

