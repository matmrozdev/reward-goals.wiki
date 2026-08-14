# Engineering Principles

## Type safety

TypeScript should use strict settings where practical. Types should communicate domain intent rather than merely satisfy the compiler.

## Validation

All external input is untrusted. Validation belongs at system boundaries, with the backend remaining authoritative even when the mobile application also validates for usability.

## Security

Secrets must never be committed. Sensitive configuration should be supplied through environment variables or suitable secret-management systems. Authorization and resource ownership are enforced server-side.

## Testing

Tests should prioritize observable behavior and important business rules. Backend integration tests should cover critical paths such as authentication, authorization, ownership isolation, and progress-state transitions.

## CI/CD

Automated checks should grow with the project and include, as appropriate:

- linting;
- formatting validation;
- type checking;
- tests;
- builds;
- security analysis;
- mobile release automation.

GitHub Actions is the selected CI platform. A capability should be described as operational only after its workflow is present and exercised in the repository.

## Observability

Errors and unexpected behavior should become observable through appropriate structured logging, monitoring, and crash-reporting tools. Tooling choices should follow concrete operational needs rather than precede them.

## Maintainability

- Prefer clear ownership and small, reviewable changes.
- Avoid abstractions without a demonstrated use case.
- Keep public documentation aligned with implemented behavior.
- Keep detailed implementation knowledge close to code, tests, schemas, and API contracts.

