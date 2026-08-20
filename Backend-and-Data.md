# Backend and Data

## Responsibilities

The backend is responsible for:

- authentication and authorization;
- input validation;
- business rules;
- goal management;
- progress calculation;
- reward state;
- persistence.

The mobile client is not a trusted source for business-critical state.

## API

Communication between the mobile application and backend uses a REST API. Endpoints should follow consistent conventions and return predictable HTTP responses.

OpenAPI/Swagger documentation should evolve with implemented endpoints so consumers can discover the current contract without relying on duplicated prose.

## Database direction

PostgreSQL is the selected relational database. Prisma is intended to provide:

- schema definition;
- versioned migrations;
- type-safe database access.

Database schema changes should be made through migrations and committed to version control. The schema and migration history—not this Wiki—will be the source of truth for table-level implementation details.

The current authentication schema contains users and refresh sessions. User
emails are normalized before persistence, password hashes are never returned,
and only refresh-token digests are stored. Refresh-session consumption and
replacement occur transactionally.

The Goal schema and authenticated REST API are implemented under
[#40](https://github.com/matmrozdev/reward-goals/issues/40). The backend stores
user-owned finite and ongoing Goals, canonical weekday schedules, historical
count-progress entries, and one optional reward definition. Ownership and
authoritative lifecycle, completion, archival, and reward state are enforced
by backend queries and transactional domain logic. Dedicated real-database Goal
integration coverage remains pending under
[#41](https://github.com/matmrozdev/reward-goals/issues/41).

## Data ownership

User-owned resources must be scoped to the authenticated user in backend queries and domain logic. Identifier knowledge alone must never grant access to another user's data.
