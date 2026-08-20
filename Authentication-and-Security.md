# Authentication and Security

## Authentication flow

Authentication is implemented as a collaboration between the mobile application and NestJS backend. The MVP flow supports:

- registration;
- login;
- access tokens;
- refresh tokens;
- protected API endpoints;
- session restoration;
- logout.

The API normalizes email addresses during registration, stores bcrypt password
hashes, and returns public user data without password fields. Login issues a
short-lived JWT access token and a longer-lived refresh token. Access tokens
authorize protected requests such as `GET /auth/me`.

Refresh tokens represent one-time server-side sessions. Only a SHA-256 digest
is persisted with the session record. A successful refresh atomically revokes
the previous session and creates a replacement, so replay and concurrent reuse
are rejected. Logout revokes the active refresh session.

The mobile client keeps access tokens in memory. Native Android and iOS clients
store the refresh token with Expo SecureStore and rotate it during session
restoration. Web sessions remain in memory and end when the page reloads rather
than writing refresh tokens to browser storage.

### Implemented session lifecycle

```mermaid
sequenceDiagram
    actor User
    participant Mobile as Mobile application
    participant API as NestJS API
    participant DB as PostgreSQL

    User->>Mobile: Register with email and password
    Mobile->>API: POST /auth/register
    API->>DB: Store normalized email and password hash
    API-->>Mobile: Public user

    User->>Mobile: Log in
    Mobile->>API: POST /auth/login
    API->>DB: Verify credentials and create refresh session
    API-->>Mobile: User, access token, refresh token
    Note over Mobile: Keep access token in memory<br/>Securely persist native refresh token

    Mobile->>API: Protected request with access token
    alt Access token is valid
        API-->>Mobile: Protected response
    else Access token is expired
        API-->>Mobile: 401 Unauthorized
        Note over Mobile: Concurrent requests share one<br/>single-flight refresh operation
        Mobile->>API: POST /auth/refresh
        API->>DB: Atomically revoke old session<br/>and create replacement
        API-->>Mobile: Rotated access and refresh tokens
        Mobile->>API: Retry original request once
        API-->>Mobile: Protected response
    end

    User->>Mobile: Log out
    Mobile->>API: POST /auth/logout with refresh token
    API->>DB: Revoke refresh session
    API-->>Mobile: 204 No Content
    Note over Mobile: Clear local session material
```

The current authentication API is documented through Swagger and covered by
unit and real-database integration tests. GitHub issues
[#10](https://github.com/matmrozdev/reward-goals/issues/10),
[#11](https://github.com/matmrozdev/reward-goals/issues/11),
[#12](https://github.com/matmrozdev/reward-goals/issues/12),
[#13](https://github.com/matmrozdev/reward-goals/issues/13), and
[#14](https://github.com/matmrozdev/reward-goals/issues/14) define the detailed
acceptance criteria. The coordinated delivery is tracked by
[#34](https://github.com/matmrozdev/reward-goals/issues/34).

## Authentication versus authorization

Authentication determines who the user is.

Authorization determines whether that user can access or modify a resource.

A valid session is not sufficient permission to access every resource. Resource ownership must always be validated by the backend.

## Security principles

- Sensitive authentication material must not be stored in insecure, general-purpose mobile storage.
- External input is untrusted and must be validated at system boundaries.
- Secrets and credentials must never be committed to the repository.
- Sensitive configuration belongs in environment variables or an appropriate secret-management system.
- Error responses should be useful without exposing credentials, tokens, internals, or another user's data.
- Security-critical behavior should be covered by automated tests, especially authentication, authorization, and ownership boundaries.

Detailed defensive controls, secrets, infrastructure topology, and incident procedures do not belong in this public Wiki.
