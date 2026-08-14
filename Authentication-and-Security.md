# Authentication and Security

## Authentication flow

Authentication is designed as a collaboration between the mobile application and NestJS backend. The intended MVP flow supports:

- registration;
- login;
- access tokens;
- refresh tokens;
- protected API endpoints;
- session restoration;
- logout.

This page describes the agreed direction. The API contract and tests will define implemented behavior as authentication is delivered.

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

